# Iter7 — CDU14: listas de espera (CFG-07)

| | |
|---|---|
| **Rama** | `feature/iter07-cdu14-listas-espera` |
| **PR** | [#48](https://github.com/IsmaelCaballero/PrISO2-25-26/pull/48) (draft, `Ref:` a la issue, sin `Closes`) |
| **Issue** | [#47](https://github.com/IsmaelCaballero/PrISO2-25-26/issues/47) CDU14 |
| **Tag al cerrar** | `cfg-iter07` |

**Qué se hizo**: se abre **una capacidad nueva** en el sistema, la **cola de espera de pruebas**.
El objetivo no era solo «meter gente en una lista», sino demostrar que la **maquinaria TDOP
construida en Iter5 para CDU12 vale también para un CDU nuevo**: matriz A–H, pares 2-way,
proyecciones versionadas, mapa canónico de estados esperados y doc de TC humanos generado.

> **Nota de alcance**: la **reubicación por urgencia clínica la ordena el facultativo**, no el
> sistema. Aquí se modela como **cambio de prioridad** con su **auditoría de reubicaciones**
> (RF14.3): el sistema aplica y deja rastro, no decide clínicamente.

---

## Requisitos que cubre (RF14)

| Requisito | Qué se implementó |
|---|---|
| RF14.1 | Alta en la lista de espera desde una solicitud de la CDU06 y desde una cita cancelada |
| RF14.2 | Cola ordenada por prioridad (escala CDU06) y, a igualdad de prioridad, por fecha de solicitud |
| RF14.3 | Reubicación por cambio de prioridad con **auditoría de reubicaciones** |
| RF14.4 | Retirada de la cola con motivo |
| RF14.5 | Asignar cita desde la cola consumiendo hueco de la CDU13 sin duplicar la política de CDU12 |

**RF14.6 — qué queda fuera y por qué**: el enunciado no fija un límite máximo de espera ni
alarmas por tiempo en cola; cualquier umbral sería un requisito inventado y la política de
escalado es clínica (la decide el facultativo, igual que la reubicación). La cola **sí expone
la información para decidirlo** — `posicion`, `total` y `fechaSolicitud` en cada entrada — de modo
que la política se pueda montar encima sin cambiar el contrato. Se anota como hueco deliberate.

---

## Componentes que cambian

| Componente | Versión | Trabajo realizado |
|---|---|---|
| `iso2-common` | **1.2.0** (MINOR, D23) | `ListaEsperaFacade` con los **8 endpoints de la cola**; DTOs anidados con validación en el compacto del `record`; dos excepciones de contrato (`ListaEsperaNoEncontradaException`, `ListaEsperaConflictoException`). Baselines de `CitaFacade`, `AgendaFacade`, `SolicitudFacade` y `InteropFacade` **sin tocar** |
| `iso2-citas` | **1.2.0** (MINOR) | `ListaEspera` (entidad con estado, prioridad CDU06 y **bloqueo optimista `@Version`**), `AuditoriaEspera` (cadena SHA-256 con génesis propio), dos repositorios, `ListaEsperaServicio`, `ListaEsperaControlador` y `ListaEsperaManejadorErrores` |
| `iso2-seguridad` | sin cambio de versión | dos permisos nuevos en la matriz: `lista_espera:leer` / `lista_espera:escribir` |
| `iso2-server-app` | 1.1.0 | reglas RBAC para `/api/listas-espera/**` y migración **`V1.6.0__cdu14_listas_espera.sql`** (h2 y MySQL espejo) |
| `iso2-client-app` | 1.1.0 | sin cambios de código (la cola es REST; el cliente web no consume la cola en este iter) |

**Reutilización de CDU12 (D09)**: `CitaServicio`, `MaquinaEstados` y `AuditoriaCitas` no se
duplicaron. El alta y la reubicación **no escriben en la cadena de citas** (no son eventos de
cita), pero el **asignar** delega el hueco en `CitaServicio.creaCita`, que es donde se protege el
hueco, se dispara la auditoría de citas y quedan **ambas escrituras en la misma transacción**.

---

## El modelo, en cuatro decisiones

* **Orden determinista sin columna de posición**: la posición se calcula con
  `ListaEspera.porOrdenDeEspera()` (prioridad CDU06 descendente, luego `fechaSolicitud` FIFO,
  luego `esperaId` para desempatar). Guardar la posición habría obligado a reescribir N filas en
  cada reubicación y habría hecho el orden dependiente del historial de escrituras.
* **Estados explícitos de la entrada** (`ACTIVA`, `ASIGNADA`, `RETIRADA`) con **transiciones
  prohibidas que devuelven 409 con código propio**, no un genérico.
* **Bloqueo optimista `@Version`** en la cola: dos `prioridad`/`retirar` concurrentes sobre la
  misma entrada producen un 409 por versión (**409 `CONFLICTO_ENTRADA_NO_ACTIVA`**, D10) en vez de
  la doble escritura que apareció en la TC14-E10.
* **Auditoría de reubicaciones con eslabón propio**: la cola tiene **su propia cadena**
  (`AuditoriaEspera`, génesis encadenado, huella SHA-256 y `verificacion()` anti-manipulación) con
  eslabones `ALTA`, `REUBICACION` y `RETIRADA`. Las reubicaciones **no manchan la cadena de citas**,
  que sigue con sus 5 eventos; por eso TC12-F* de CDU12 no cambió.

## API y RBAC (la matriz de permisos, ampliada)

| Método HTTP y ruta | Roles con acceso | Permiso |
|---|---|---|
| `POST /api/listas-espera` | `ADMINISTRADOR`, `RECEPCIONISTA` | `lista_espera:escribir` |
| `GET /api/listas-espera` (filtros `estado`/`pruebaCodigo`/`profesionalId`, `posicion` y `total`) | `ADMINISTRADOR`, `MEDICO`, `RECEPCIONISTA` | `lista_espera:leer` |
| `GET /api/listas-espera/{esperaId}` | idem lectura | `lista_espera:leer` |
| `POST /api/listas-espera/{esperaId}/prioridad` | `ADMINISTRADOR`, `RECEPCIONISTA` | `lista_espera:escribir` |
| `POST /api/listas-espera/{esperaId}/asignar` | `ADMINISTRADOR`, `RECEPCIONISTA` | `lista_espera:escribir` |
| `POST /api/listas-espera/{esperaId}/retirar` | `ADMINISTRADOR`, `RECEPCIONISTA` | `lista_espera:escribir` |
| `GET /api/listas-espera/{esperaId}/auditoria` | idem lectura | `lista_espera:leer` |
| `GET /api/listas-espera/auditoria-verificable` | idem lectura | `lista_espera:leer` |

`TECNICO` y `CELADOR` quedan **fuera** de la cola: no tienen ninguno de los dos permisos en la
matriz, y los TC14-02 y TC14-03 lo comprueban (403 `ACCESO_DENEGADO`). Las rutas de escritura
responden 403 **antes de validar el cuerpo** y **sin dejar rastro**, igual que en CDU12/CDU13/CDU19.

## Fichas de Javadoc

Con **D32** los enlaces de Javadoc quedan **en `develop`** (`https://ismaelcaballero.github.io/PrISO2-25-26/…`);
en la rama del PR aún devuelven 404 y **es lo esperado**, no un fallo: Pages solo publica la rama por
defecto, así que el enlace queda operativo tras el merge.

| Clase | Ficha |
|---|---|
| `ListaEspera` (entidad, orden determinista) | [Javadoc](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/citas/dominio/ListaEspera.html) |
| `AuditoriaEspera` (cadena propia con `REUBICACION`) | [Javadoc](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/citas/dominio/AuditoriaEspera.html) |
| `ListaEsperaServicio` (política de cola) | [Javadoc](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/citas/servicio/ListaEsperaServicio.html) |
| `ListaEsperaControlador` (los 8 endpoints) | [Javadoc](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/citas/web/ListaEsperaControlador.html) |
| `ListaEsperaManejadorErrores` (tabla de 400/404/409/415) | [Javadoc](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/citas/web/ListaEsperaManejadorErrores.html) |
| `ListaEsperaFacade` (contrato + DTOs en `common`) | [Javadoc](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/citas/ListaEsperaFacade.html) |
| Paquetes del módulo | [`es.uclm.iso2.citas`](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/citas/package-summary.html) · [`es.uclm.iso2.common.citas`](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/citas/package-summary.html) |

---

## Diagramas del modelo (UML)

Fuentes **PlantUML** en [`docs/modelo/iter07/`](https://github.com/IsmaelCaballero/PrISO2-25-26/tree/develop/docs/modelo/iter07),
con el README del iter y una **base de hechos contrastada** (`base-hecha-cdu14.txt`).

### Casos de uso

![Casos de uso de CDU14](https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter07-cdu14-casos-uso.png)

### Clases de análisis

![Clases de análisis de CDU14](https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter07-cdu14-clases-analisis.png)

### Clases de diseño

![Clases de diseño de CDU14](https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter07-cdu14-clases-diseno.png)

### Secuencia: alta, reubicación y asignar

![Secuencia de CDU14](https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter07-cdu14-secuencia.png)

---

## Testing, métricas y puertas

* **Pruebas**: **1.092** en el reactor (**0 fallos**, **0 saltadas**), frente a 839 en Iter6.
  En `iso2-citas` **696**: `Cdu14MatrizTdopTest` **253**, `Cdu12MatrizTdopTest` 172,
  `CitaServicioTest` 30, `MaquinaEstadosTest` 15, `CitaControladorTest` 11, `Cdu12ConcurrenciaTest` 5,
  `Arquitectura*` 4, `ContratoBaselineTest` 1.
* **Cobertura JaCoCo** medida sobre los `target/` de un `verify` completo (no del verde de CI):
  * reactor **2.059/2.376 líneas (86,7 %)** y **621/809 ramas (76,8 %)** — Iter6: 87,0 / 75,9;
  * `iso2-citas` **93,5 % líneas y 89,5 % ramas** ( Iter6: 93,3 / 86,8);
  * `iso2-common` **0/164 líneas y 0/56 ramas**: deuda D-08, sin puerta declarada.
* **Puertas**: se cumplen las **R2 alfa** (≥70 % líneas y ≥55 % ramas). Como en Iter6, las puertas
  **alfa** están en verde **solo para los módulos con política propia**; quedan las dos **beta**
  (≥80 % y ≥70 %) y D-08.
* **Tamaño** (recuento medido sobre `git` con el mismo criterio en los dos extremos):
  * producción **15.454 líneas en 191 ficheros** (Iter6: 13.343 en 181), de las que **2.089 líneas
    en 10 ficheros nuevos** son la cola;
  * test **12.377 líneas en 64 ficheros** (Iter6: 10.646 en 63), **+1.731 líneas** con el ejecutor
    de la matriz; ratio test/producción **0,80**.

### La matriz TDOP de CDU14: 253 casos y sus tablas

Ejecutor **parametrizado** `es.uclm.iso2.citas.tdop.Cdu14MatrizTdopTest` (una prueba por fila de la
matriz, no escritas a mano). Definición canónica [`docs/test/iter07/tdop-cdu14-espec.json`](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/docs/test/iter07/tdop-cdu14-espec.json);
proyecciones leibles en [`docs/test/iter07/tdop-cdu14.md`](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/docs/test/iter07/tdop-cdu14.md)
y CSVs para el ejecutor en `iso2-citas/src/test/resources/tdop/cdu14-*.csv`.

| Tabla | Operación | Modo | Filas |
|---|---|---|---|
| A | lectura de la cola: orden determinista y filtros | pairwise | 40 |
| B | alta en la cola: clases de equivalencia de la entrada y primera capa del doble clic | pairwise | 55 |
| C | operaciones sobre una entrada: máquina de estados y precedencias entre códigos | filas | 30 |
| D | reubicación por cambio de prioridad: cola esperada explícita y doble clic de reubicación | filas | 27 |
| E | secuencias de doble clic y concurrencia: el segundo golpe no escribe nada | filas | 12 |
| F | asignar cita desde la cola: franja horaria, protección del hueco y aptitud de la solicitud | pairwise | 64 |
| G | auditoría de la cola: cadena propia con eslabón `REUBICACION` y verificación anti-manipulación | filas | 12 |
| H | conjetura de errores sobre la cola | conjetura | 13 |

* **Pares 2-way**: cubiertos **el 100 % en las tres tablas `pairwise`** — A **90/90**, B **186/186**,
  F **439/439** (**715 pares obligatorios en total**), el mismo umbral que CDU12. La reducción que
  aporta el pairwise también se mide: A **1.050 combinaciones → 40 filas**, B **7.560 → 55**,
  F **29.160 → 64**. Las tablas C, D, E y G son **enumeradas** por su naturaleza (máquina de estados,
  cola esperada explícita, secuencias y cadena de auditoría), no pairwise.
* **El mapa canónico** ([`cdu14-esperados.csv`](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-citas/src/test/resources/tdop/cdu14-esperados.csv))
  fija **19 estados**: `CREADO` 201, `ASIGNADO` 201, `INVALIDOS`/`FILTRO_INVALIDO`/`CUERPO_ILEGIBLE`
  400 `DATOS_INVALIDOS`, `PRUEBA_NO_ENCONTRADA` y `SOLICITUD_NO_ENCONTRADA` y `RUTA_INEXISTENTE` 404,
  `NO_ENCONTRADA` 404 `LISTA_ESPERA_NO_ENCONTRADA`, los seis 409 con código propio
  (`SOLICITUD_NO_APTA`, `ALTA_DUPLICADA`, `NO_ACTIVA`, `REDUNDANTE`, `HUECO_OCUPADO`,
  `FUERA_DE_FRANJA`), `UN_OK_Y_OTRO_409` para las secuencias concurrentes, `CONTENIDO` 415
  `CONTENIDO_NO_ACEPTADO` y `METODO` 405.
* **Doc de TC humanos** con **14 casos**: [`docs/tc/cdu14-tc-humanos.md`](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/docs/tc/cdu14-tc-humanos.md)
  (**TC14-01 a TC14-09** de ejecución humana y **TC14-E01 a TC14-E05** de verificación automática).
  El bloque TDOP final está **regenerado desde la spec**, no escrito a mano.

### Los dos hallazgos de la tabla H

La conjetura sistemática (D33 §4: entrada ilegitima, colisión de ruta, dobles intentos y métodos
no declarados) dio dos resultados **distintos**, y conviene contarlos por separado:

* **H02 `CONTENT-TIPO-ERRONEO` era un defecto real de código**. El `@ExceptionHandler(Exception.class)`
  de `ListaEsperaManejadorErrores` se comía el `HttpMediaTypeNotSupportedException` que lanza Spring
  antes de entrar al método, de modo que un `Content-Type: text/plain` en el alta devolvía **500
  `ERROR_INTERNO`** en lugar del 415 del contrato. El contrato de la cola no declaraba el código
  estable de contenido, así que la fila estaba en rojo **por status y por código**. Arreglado de
  acuerdo con la convención ya usada en `CatalogoManejadorErrores`: 415 con
  **`CONTENIDO_NO_ACEPTADO`** (DEF-16, familia F4).
* **H06 `FILTRO-CON-PARAM-REPETIDO` era una conjetura especulativa, no un defecto**. Se había
  asumido «400 porque se le escapa», pero **Spring ya resuelve el parámetro repetido** uniéndolo en
  una sola cadena (`?pruebaCodigo=api-prueba&pruebaCodigo=api-otra` → `api-prueba,api-otra`), que el
  filtro rechaza por no existir en el catálogo. El comportamiento real es **correcto y más alineado
  con RF14.2** de lo que decía la matriz: 400 `DATOS_INVALIDOS`. Se corrigió la **especulación**
  (familia F3), no el código, y D33 permite explicitamente alinear en verde las filas H.
* **Además, la tabla E destapó un defecto real de integridad**: dos operaciones concurrentes sobre la
  misma entrada escribían dos veces (**TC14-E10**). Le faltaba **bloqueo optimista `@Version`** a la
  cola, como ya tenía CDU12 (**D10**). Añadido, con columna `version` en `V1.6.0` (h2 y MySQL) y
  409 `CONFLICTO_ENTRADA_NO_ACTIVA` para el perdedor (DEF-17, familia F4).

El recuento completo de defectos del iter, con su familia, está en
[`TASADEFECTOS.md`](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/TASADEFECTOS.md).

### Continuidad con lo ya probado

Ningún baseline se rompió: `ContratoBaselineTest` de `common`, `citas` y `seguridad` siguen verdes,
y las matrices de **CDU16/CDU17/CDU13/CDU06/CDU12/CDU19** no cambió ninguna fila. Las TC12-F* de
CDU12 siguen igual porque las reubicaciones de la cola **no escriben en la cadena de citas**.

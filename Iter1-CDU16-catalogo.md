# Iter1 · CFG-01 — CDU16: Configurar parámetros (catálogo de pruebas)

**CDU:** CDU16 (RF16) · **Configuración:** CFG-01 · **Rama:** `feature/iter01-cdu16-catalogo` ·
**PR:** [#10](https://github.com/IsmaelCaballero/PrISO2-25-26/pull/10) (fusionado, merge `df09bca`) ·
**Tag:** `cfg-iter01` · **Issue:** #9 (cerrada) · **Fecha:** 07/11/2026

Catálogo de pruebas de imagen con código único, parámetros de preparación (protocolo) y
administrativos (política), baja lógica (una prueba en uso no se borra), códigos no reutilizables y
auditoría SHA-256 encadenada de todo cambio.

## Componentes que cambian

| Componente | Versión | Trabajo realizado |
|---|---|---|
| `iso2-common` | 1.0.0 → **1.1.0** | `PruebaCatalogoFacade` ampliada con DTOs record y excepciones `CatalogoNoEncontradoException`/`CatalogoConflictoException`; se apoyan en `Paginacion`/`ApiError` del baseline; contratos congelados por minor |
| `iso2-catalogo` | 1.0.0 → **1.1.0** | dominio `TipoPrueba` + `Protocolo`/`Politica` embebidos; servicio con unicidad de código y baja lógica idempotente; auditoría SHA-256 encadenada (`auditoriaVerificable()`); REST `/api/catalogo/pruebas` (201/200/204 + `/{codigo}/reactivar`, errores 400/404/409 con `ApiError`) — 24/24 tests, JaCoCo 96,5 % |
| `iso2-server-app` | 0.1.0 → **0.1.1** | Flyway `V1.1.0__cdu16_catalogo.sql`; RBAC transitorio Basic BCrypt (JWT llega en Iter2/CDU17); smoke 401/403/200/201/400 — 6/6 |
| `iso2-client-app` | 0.1.0 → **0.1.1** | `ApiClienteCatalogo`/`ApiException` + `VistaAdminCatalogo` — 6/6, capa `api` 79,2 % (UI JavaFX fuera del gate) |

## Diagramas (PlantUML, D31)

Fuentes en [`docs/modelo/iter01`](https://github.com/IsmaelCaballero/PrISO2-25-26/tree/develop/docs/modelo/iter01) (`.puml` + `.png` versionados; bajo cada diagrama hay un enlace al PNG a tamaño completo).

**Casos de uso** — Administrador + roles en solo consulta; UC16.1-6 dentro del sistema y UC7 de
auditoría encadenada fuera de la frontera, con `<<include>>` desde los UC de escritura.

<img src="https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter01-cdu16-casos-uso.png" alt="CDU16 casos de uso" width="620"/>

[Ver a tamaño completo](https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter01-cdu16-casos-uso.png)

**Secuencia** — alta de prueba: flujo principal + `alt` por conflicto de código (409).

<img src="https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter01-cdu16-secuencia.png" alt="CDU16 secuencia" width="620"/>

[Ver a tamaño completo](https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter01-cdu16-secuencia.png)

**Clases de análisis** — conceptos del dominio: prueba, protocolo, política, auditoría encadenada.

<img src="https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter01-cdu16-clases-analisis.png" alt="CDU16 clases de analisis" width="620"/>

[Ver a tamaño completo](https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter01-cdu16-clases-analisis.png)

**Clases de diseño** — implementación real 1.1.0: fachada + DTOs, entidad JPA + embebidos,
repositorios, servicio, controlador, advice y cliente JavaFX.

<img src="https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter01-cdu16-clases-diseno.png" alt="CDU16 clases de diseno" width="900"/>

[Ver a tamaño completo](https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter01-cdu16-clases-diseno.png)

## Clases creadas (Javadoc)

Cada nombre enlaza a su ficha de Javadoc de la **última compilación de `develop`** (regla D32); el
estado exacto de CFG-01 es el del tag `cfg-iter01`.

| Clase | Rol |
|---|---|
| [PruebaCatalogoFacade](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/catalogo/PruebaCatalogoFacade.html) | contrato CDU16 ampliado a 1.1.0, con los records anidados `PruebaImagenDTO`, `ProtocoloDTO` y `PoliticaDTO` |
| [CatalogoNoEncontradoException](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/catalogo/CatalogoNoEncontradoException.html) · [CatalogoConflictoException](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/catalogo/CatalogoConflictoException.html) | excepciones de dominio del contrato (→ 404 / 409) |
| [TipoPrueba](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/catalogo/dominio/TipoPrueba.html) | entidad JPA con `codigo` único, baja lógica y métodos de invariantes |
| [Protocolo](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/catalogo/dominio/Protocolo.html) · [Politica](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/catalogo/dominio/Politica.html) | embebidos de preparación y política administrativa |
| [AuditoriaCatalogo](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/catalogo/dominio/AuditoriaCatalogo.html) | registro de auditoría con `hashAnterior`/`hash` SHA-256 encadenado y `auditoriaVerificable()` |
| [TipoPruebaRepositorio](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/catalogo/repositorio/TipoPruebaRepositorio.html) · [AuditoriaCatalogoRepositorio](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/catalogo/repositorio/AuditoriaCatalogoRepositorio.html) | acceso a datos Spring Data JPA |
| [CatalogoServicio](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/catalogo/servicio/CatalogoServicio.html) | caso de uso: alta/edición/baja lógica/reactivación + auditoría |
| [CatalogoControlador](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/catalogo/web/CatalogoControlador.html) | REST `/api/catalogo/pruebas` (201/200/204 + `/reactivar`) |
| [CatalogoManejadorErrores](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/catalogo/web/CatalogoManejadorErrores.html) | `@RestControllerAdvice` → 400/404/409 con `ApiError` |
| [ConfigSeguridad](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/server/ConfigSeguridad.html) | RBAC transitorio Basic BCrypt del server-app (se sustituye en Iter2) |
| [ApiClienteCatalogo](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/client/api/ApiClienteCatalogo.html) · [ApiException](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/client/api/ApiException.html) | capa no-UI del cliente: llamadas HTTP al catálogo |
| [VistaAdminCatalogo](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/client/ui/VistaAdminCatalogo.html) | pantalla JavaFX de administración del catálogo |

## Puertas de CFG-01

- Técnicas (verdes): CI `mvn -B verify javadoc:javadoc`, JaCoCo del módulo, smoke HTTP en server-app;
  matriz TDOP de 115 casos en verde desde 09/11/2026 (D33, ver Testing).
- Humanas: **TC de CDU16** (D28) — [`docs/tc/cdu16-tc-humanos.md`](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/docs/tc/cdu16-tc-humanos.md)
  **relleno y ejecutado el 09/11/2026**: 6 TC (TC16-01…06), 5 pasan; TC16-03 queda como hallazgo de
  Iter3/4. Excepción autorizada a D28: los ejecutó el agente vía HTTP (no JavaFX); queda anotado en
  la columna de ejecutor y en la nota del propio doc.

## Testing

### Baseline en el tag `cfg-iter01` (07/11/2026)

Medición real con `mvn -B -ntp verify` ejecutado sobre el tag `cfg-iter01` (BUILD SUCCESS):

- **47 tests en total** (14 heredados de CFG-00 + **33 nuevos** de esta CFG):
  - `iso2-catalogo` **24**: `CatalogoServicioTest` ×10 (unicidad de código, baja lógica idempotente
    que no borra una prueba en uso, reactivación, cadena SHA-256 verificable),
    `CatalogoControladorTest` ×9 (MockMvc: 201/200/204 y 400/404/409 con `ApiError`),
    `ArquitecturaCatalogoTest` ×4 (ArchUnit: capas dominio→servicio→web sin saltos) y
    `ContratoBaselineTest` ×1.
  - `iso2-server-app` **6**: `CatalogoApiSmokeTest` ×5 (HTTP real + H2 + Flyway: 401 sin credencial,
    403 rol sin permiso, 200/201/400) y `Iso2ServerApplicationTests` ×1.
  - `iso2-client-app` **6**: `ApiClienteCatalogoTest` ×5 (contra servidor HTTP real, no mocks) y
    `ClienteCaparazonTest` ×1.
- **JaCoCo** (umbral por módulo, D24): `iso2-catalogo` 96,5 % líneas / 75 % ramas,
  `iso2-client-app` 79,2 % / 75 %, `iso2-server-app` 91,7 %; puerta subida a **≥ 60 %** en los tres
  módulos activos (el resto sigue en 0,00 hasta activar su CDU).
- **CI** `construir` en verde en el PR #10 (compilar + testear + Javadoc de los 14 módulos).

### Rediseño TDOP (D33) — 09/11/2026, PR #36 (merge `f43721c`)

Método: **clases de equivalencia + teorema de los valores límite + conjetura de errores**, compuestos
con **pairwise** (todo par de niveles de factores distintos queda cubierto). Un mismo ID de caso vale
a la vez para el JUnit parametrizado y para la tabla de TC humanos.

**Clase probada:** [`Cdu16MatrizTdopTest`](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-catalogo/src/test/java/es/uclm/iso2/catalogo/tdop/Cdu16MatrizTdopTest.java)
(package `es.uclm.iso2.catalogo.tdop`, documentada con Javadoc y `@DisplayName` por id de caso):
ejecuta cada fila del CSV como caso parametrizado contra la **API real** con `TestRestTemplate` en
puerto aleatorio. Dibujada en
[`cdu16-clases-diseno.puml`](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/docs/modelo/iter01/cdu16-clases-diseno.puml)
antes de escribir su código (D31).

| Tabla | Operación | Modo | Filas |
|---|---|---|---|
| A | Alta (POST `/api/catalogo/pruebas`) | pairwise (1400 combinaciones → 33; pares 108/108) | 33 |
| B | Modificación (PUT `/api/catalogo/pruebas/{codigo}`) | pairwise | 15 |
| C | Listado (GET `/api/catalogo/pruebas`) | pairwise | 36 |
| D | Estados del recurso (GET/DELETE `/{codigo}` y PUT `/reactivar`) | filas | 9 |
| E | Conjetura de errores (casos explícitos, sin combinación) | conjetura | 22 |
| **Total** | | | **115** |

Evidencia versionada: [`docs/test/iter01/tdop-cdu16.md`](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/docs/test/iter01/tdop-cdu16.md)
(niveles, criterios, leyenda de tokens y estados esperados) + spec generadora
`tdop-cdu16-espec.json` + 6 CSV duplicados en `docs/test/iter01/` y
`iso2-catalogo/src/test/resources/tdop/` (hashes idénticos). Generador: `tools/pairwise.py`
(semilla 20261108); las tablas del doc de TC se regeneran con `tools/tc_plantillas.py` y solo se
editan entre los marcadores `TDOP:BEGIN/END`.

**Trazas y ajustes de contrato (paso en rojo → spec corregida, código intacto):** la spec inicial
dejó el paso en rojo con **16 fallos** sobre los 115 casos (12 × `expected: null but was:
DATOS_INVALIDOS`, 4 × `expected: 409 but was: 400`). Ambos son desajustes del contrato, arreglados
en la spec:

1. Cuerpo ilegible (vacío / JSON malformado / tipo erróneo): devuelve **400 con código
   `DATOS_INVALIDOS`**; el consejo global no distingue solicitud ilegible de fuera de clase
   (hallazgo anotado: la spec mantiene `SOLICITUD_MALFORMADA` con `esperadoCodigo: DATOS_INVALIDOS`).
2. Las cotas del DTO (D35) se aplican **antes** de mirar el duplicado: código repetido + cuerpo
   inválido = 400, no 409 (niveles `AUSENTE`/`CERO` marcados fuera de clase y conjetura `TC16-E22`
   que fija la precedencia).

Incluye además las **cotas del contrato validadas en el servicio** (ADR **D35**, commit `b2f7356`,
clase `LimitesCatalogo`): código 40 · nombre 120 · categoría 20 y lista blanca `RX/TAC/RM/ECO/
MED-NUC/DENS/OTRO` · protocolo 1000 · duración 1440 · ayuno 720 h · plazo de cancelación 8760 h ·
máximo de cancelaciones 100, todas con **400 `DATOS_INVALIDOS`** en lugar del 500 de la BD, y **415
`CONTENIDO_NO_ACEPTADO`** para `Content-Type` no soportado.

Medición final (`mvn -o -pl iso2-catalogo -am test`, BUILD SUCCESS):

- **139 tests, 0 fallos** en `iso2-catalogo` (24 heredados + **115 TDOP**, todos ejecutados): 115/115.
- **JaCoCo real de `iso2-catalogo`: 97,5 % líneas (195/200) y 82,5 % ramas (33/40)**, por encima de
  la puerta `jacoco.line.min=0.60`.

### Testeo humano (D28) — ejecutado 09/11/2026

Los 6 TC de la plantilla (5 generados por TDOP + 1 de permisos RBAC) se rellenaron y ejecutaron vía
HTTP contra el `iso2-server-app` en marcha con BD H2 nueva (Flyway V1.1.0→V1.4.0) y login JWT de
`admin`/`medico`/`celador`:

| TC | Resultado |
|---|---|
| TC16-01 alta + lectura | **sí** (201 / 200) |
| TC16-02 código duplicado | **sí** (409 `CODIGO_DUPLICADO`) |
| TC16-03 borrar en uso | **no cubre el mínimo SQ en Iter1**: no hay guardia "en uso" (llega con citas/agendas en Iter3/4); la baja lógica y la reactivación sí funcionan |
| TC16-04 payload inválido | **sí** (3× 400 `DATOS_INVALIDOS` + 404) |
| TC16-05 auditoría | **sí** en H2: 5 asientos con actor/acción y `hash_anterior` encadenado, 0 roturas; las operaciones fallidas no dejan asiento. Hallazgo: no hay endpoint de historial y `GET …/auditoria` da 401 en lugar de 404 (→ Iter2) |
| TC16-06 permisos | **sí** (lectura para cualquier autenticado, escritura solo `ADMINISTRADOR`: 403 `FORBIDDEN`, sin token 401) |

[← Wiki](Home)

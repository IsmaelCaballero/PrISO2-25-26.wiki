# Iter5 · CFG-05 — CDU12: Gestionar citas (motor de huecos y ciclo de vida de la cita)

**CDU:** CDU12 (RF12) · **Configuración:** CFG-05 · **Rama:** `feature/iter05-cdu12-citas` ·
**PR:** [#42](https://github.com/IsmaelCaballero/PrISO2-25-26/pull/42) **fusionado por Ismael el 14/11**
(merge `08a7ed8`, 12 commits de código) + [#43](https://github.com/IsmaelCaballero/PrISO2-25-26/pull/43) de
**cierre** con la matriz TDOP D33 y los docs, pendiente de fusión ·
**Tag:** `cfg-iter05` (se aplica sobre la fusión del PR de cierre #43, no sobre `08a7ed8`: la matriz D33 y
las puertas de docs caen en ese PR) · **Issue:** #40, **cerrada a mano por Ismael el 14/11** ·
**Sesiones:** 18 a 21 · **Fecha:** 15/11/2026

Un hueco libre de la **agenda de CDU13** se convierte en **cita**: la recepcionista (o el médico)
consulta los **huecos libres** de un profesional y **agenda** la solicitud de CDU06 sobre uno de ellos,
o agenda directamente. La cita recorre un **ciclo de vida de 5 estados**
(`PROGRAMADA → CONFIRMADA → REALIZADA`, con `CANCELADA` dentro del plazo de cancelación de la prueba y
`EXPIRADA` por lote) y cada operación **ocupa o libera el hueco**; al cancelar, la solicitud asociada se
**reabre** (`CITADA → CREADA`). El **motor de asignación** respeta la franja y los festivos de CDU13 y la
duración de la prueba de CDU16, y el hueco queda **protegido contra dos asignaciones simultáneas**
(decisión **D36**: bloqueo optimista `@Version` con reintento y constraint `UNIQUE` en la BD, que es quien
decide el duelo real de dos hilos). Cada operación deja **auditoria con hash SHA-256 encadenado**
(no repudio). La CFG-05 incluye además la **capa de persistencia D34** (MySQL 8.4 en Docker + DAO +
Agente), que se fusionó antes en `develop` por su propia rama y cuyo modelo también vive en
[`docs/modelo/iter05`](https://github.com/IsmaelCaballero/PrISO2-25-26/tree/develop/docs/modelo/iter05).

## Componentes que cambian

| Componente | Versión | Trabajo realizado |
|---|---|---|
| `iso2-common` | 1.1.0 (minor) | `CitaFacade`: baseline 1.0.0 congelado (`agendar`/`cancelar` + `CitaNuevaDTO`/`CitaDTO` intocados) y extensión MINOR (D22/D23) con `confirmar` / `realizar` / `reprogramar` / `listar` / `detalle` / `huecosLibres` (motor de asignación) / `expirarVencidas` y los records nuevos `DetalleCitaDTO` y `HuecoDTO`; excepciones `CitaNoEncontradaException` y `CitaConflictoException` con el enum `Conflicto` (`HUECO_OCUPADO`, `FUERA_DE_FRANJA`, `TRANSICION_INVALIDA`, `SOLICITUD_NO_APTA`, `PLAZO_CANCELACION`) |
| `iso2-citas` | 1.0.0 → **1.1.0** | implementación real de CDU12: dominio JPA `Cita` (con `Estado` de 5 valores), `CitaHueco` con `@Version` y `UNIQUE(profesional, inicio)` (D36) y `AuditoriaCitas` con hash encadenado; 3 repositorios; `CitaServicio` (motor de huecos, anti-concurrencia con reintento, reglas de precedencia y auditoría); `CitaControlador` REST y advice con códigos estables — **238 tests**, JaCoCo **95,8 %** (puerta nueva ≥ 80 %) |
| `iso2-solicitudes` | 1.1.0 → **1.2.0** (ripple MINOR) | `SolicitudFacade.marcarCitada` / `devolverACreada` y estado `CITADA` en `Solicitud.Estado`: la cita toma la solicitud (`creada` = apta) y la devuelve al cancelarla |
| `iso2-server-app` | 0.1.4 → **0.1.5-SNAPSHOT** | Flyway **dual** `V1.5.0__cdu12_citas.sql` (H2 y MySQL: tablas `cita`, `cita_hueco` con `UNIQUE` y `auditoria_citas`, semillas `SEM-CITA*` / `SEM-HUECO-*`); además ya estaba en `develop` la **capa D34** (`es.uclm.iso2.server.persistencia`: Agente H2/MySQL + DAO JDBC + `GET /api/persistencia/diagnostico`) con su puerta Testcontainers contra `mysql:8.4` |
| `iso2-client-app` | 0.1.4 → **0.1.5** | `ApiClienteCitas` (capa no-UI) + `VistaGestionCitas` (recepcionista/administrador: huecos, agendar, confirmar, reprogramar, cancelar) + `VistaConsultaCitas` (médico: solo lectura) + secciones nuevas en `NavegacionPorRol` |
| `iso2-seguridad` | sin cambio de código | matriz RBAC con `cita:leer` y `cita:escribir` (`Permiso`, `MatrizPermisos`, `ConfigSeguridad`) usada por la puerta de seguridad y por el menú del cliente |

## Diagramas (PlantUML, D31)

Fuentes en [`docs/modelo/iter05`](https://github.com/IsmaelCaballero/PrISO2-25-26/tree/develop/docs/modelo/iter05)
(`.puml` + `.png` versionados **antes** de escribir el código Java de CDU12, commiteados en `a7b88e8`;
bajo cada diagrama del README hay enlace al PNG a tamaño completo). Los PNG anchos se renderizan con
`-DPLANTUML_LIMIT_SIZE=16384` porque el límite por defecto de PlantUML recorta en silencio (lección D37).

**Casos de uso** — recepcionista y médico (médico solo lectura); UC12.1 ver huecos libres, UC12.2 agendar
(de solicitud o directa), UC12.3 confirmar, UC12.4 reprogramar, UC12.5 cancelar con motivo, UC12.6 realizar,
UC12.7 expirar vencidas y UC12.8 listar, con `<<include>>` del bloqueo de hueco (UC12.9), de la validación
de franja y festivo de CDU13 (UC12.10), del marcar/reabrir solicitud de CDU06 (UC12.11), de la auditoría
con hash encadenado (UC12.12) y de la autenticación/autorización de CDU17.

<img src="https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter05-cdu12-casos-uso.png" alt="CDU12 casos de uso" width="620"/>

[Ver a tamaño completo](https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter05-cdu12-casos-uso.png)

**Clases de análisis** — conceptos del dominio: cita (con estado y motivo de cancelación), hueco de agenda
con versión de control, franja y festivo de CDU13, solicitud de CDU06, prueba de CDU16 (duración,
`requiereCita`, plazo de cancelación), motor de asignación, máquina de estados, conflicto y auditoría
encadenada, con las invariantes del CDU.

<img src="https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter05-cdu12-clases-analisis.png" alt="CDU12 clases de analisis" width="620"/>

[Ver a tamaño completo](https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter05-cdu12-clases-analisis.png)

**Clases de diseño** — implementación real 1.1.0: `CitaFacade` (baseline + métodos MINOR y records), el
módulo `iso2-citas` (dominio / repositorio / servicio / web), el ripple `SolicitudFacade.marcarCitada` /
`devolverACreada` que sube `iso2-solicitudes` a 1.2.0, el RBAC nuevo, `ConfigSeguridad` 0.1.5 y la
migración Flyway `V1.5.0`.

<img src="https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter05-cdu12-clases-diseno.png" alt="CDU12 clases de diseno" width="900"/>

[Ver a tamaño completo](https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter05-cdu12-clases-diseno.png)

**Secuencia** — `GET /api/citas/huecos`, `POST /api/citas` con sus ramas 409 `FUERA_DE_FRANJA` /
409 `HUECO_OCUPADO` / 201, **los dos hilos reales peleando por el mismo hueco en paralelo** (`par`/`else`,
la prueba de concurrencia de CFG-05 y la decisión D36), `reprogramar` (`POST /api/citas/{id}/reprogramar`)
y `cancelar` con movimiento o liberación del hueco y reapertura de la solicitud, confirmar/realizar/expirar
con su 409 `TRANSICION_INVALIDA`, el 404 de detalle y los 403/401 de la matriz RBAC.

<img src="https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter05-cdu12-secuencia.png" alt="CDU12 secuencia" width="700"/>

[Ver a tamaño completo](https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter05-cdu12-secuencia.png)

## Clases creadas (Javadoc)

Cada nombre enlaza a su ficha de Javadoc de la **última compilación de `develop`** (regla D32); el
estado exacto de CFG-05 será el del tag `cfg-iter05` en cuanto Ismael fusione el PR de cierre **#43**.

| Clase | Rol |
|---|---|
| [CitaFacade](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/citas/CitaFacade.html) | contrato CDU12: baseline 1.0.0 congelado (`agendar`/`cancelar`) + MINOR 1.1.0 `confirmar` / `realizar` / `reprogramar` / `listar` / `detalle` / `huecosLibres` / `expirarVencidas` |
| [CitaFacade.CitaNuevaDTO · CitaDTO · DetalleCitaDTO · HuecoDTO](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/citas/CitaFacade.CitaNuevaDTO.html) | records del contrato; los dos primeros congelados desde CFG-00 y `DetalleCitaDTO`/`HuecoDTO` nuevos en 1.1.0 |
| [CitaNoEncontradaException](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/citas/CitaNoEncontradaException.html) · [CitaConflictoException](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/citas/CitaConflictoException.html) | excepciones del contrato (→ 404 / 409, con el enum `Conflicto`: `HUECO_OCUPADO`, `FUERA_DE_FRANJA`, `TRANSICION_INVALIDA`, `SOLICITUD_NO_APTA`, `PLAZO_CANCELACION`) |
| [Cita](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/citas/dominio/Cita.html) | entidad JPA: cita sobre un hueco con motivo de cancelación y transiciones gobernadas por la máquina de estados |
| [Cita.Estado](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/citas/dominio/Cita.Estado.html) | `PROGRAMADA` / `CONFIRMADA` / `REALIZADA` / `CANCELADA` / `EXPIRADA`; solo `creada` en solicitud apta y transiciones legales según el modelo |
| [CitaHueco](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/citas/dominio/CitaHueco.html) | hueco de agenda con `@Version` (bloqueo optimista) y `UNIQUE(profesional, inicio)`: la BD decide el duelo concurrente (D36) |
| [AuditoriaCitas](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/citas/dominio/AuditoriaCitas.html) | traza de auditoría con **hash SHA-256 encadenado** (cada entrada sella la anterior: no repudio RF12) |
| [CitaRepositorio](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/citas/repositorio/CitaRepositorio.html) · [CitaHuecoRepositorio](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/citas/repositorio/CitaHuecoRepositorio.html) · [AuditoriaCitasRepositorio](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/citas/repositorio/AuditoriaCitasRepositorio.html) | Spring Data JPA: listado con filtros, huecos por profesional y rango, búsqueda del hueco en conflicto |
| [CitaServicio](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/citas/servicio/CitaServicio.html) | caso de uso con reloj inyectable: motor de huecos (franja, festivo, duración), anti-duplicado, anti-concurrencia con reintento, reglas de precedencia (`TRANSICION_INVALIDA` gana a `PLAZO_CANCELACION`), marcar/reabrir solicitud y auditoría encadenada; cotas validadas en el servicio (D35) |
| [CitaControlador](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/citas/web/CitaControlador.html) | REST: `POST /api/citas`, `GET /api/citas`, `GET /api/citas/huecos`, `GET /api/citas/{id}`, `POST /api/citas/{id}/confirmar·realizar·reprogramar·cancelar`, `POST /api/citas/expirar-vencidas` |
| [CitaManejadorErrores](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/citas/web/CitaManejadorErrores.html) | `@RestControllerAdvice` → 400 `DATOS_INVALIDOS`, 404 `CITA_NO_ENCONTRADA`, 409 `CONFLICTO_HUECO_OCUPADO` / `CONFLICTO_FUERA_DE_FRANJA` / `CONFLICTO_TRANSICION_INVALIDA` / `CONFLICTO_SOLICITUD_NO_APTA` / `CONFLICTO_PLAZO_CANCELACION`, 500 `ERROR_INTERNO` |
| [SolicitudFacade](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/solicitudes/SolicitudFacade.html) | ripple 1.2.0: `marcarCitada` / `devolverACreada` + estado `CITADA` (la cita toma y devuelve la solicitud) |
| [Permiso](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/seguridad/dominio/Permiso.html) | `cita:leer` / `cita:escribir` de la matriz RBAC |
| [ApiClienteCitas](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/client/api/ApiClienteCitas.html) | capa no-UI del cliente: huecos, agendar, confirmar, reprogramar, cancelar, listado y detalle contra HTTP real |
| [VistaGestionCitas](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/client/ui/VistaGestionCitas.html) | pantalla de gestión (recepcionista/administrador): ver huecos libres, agendar, confirmar, reprogramar, cancelar con motivo |
| [VistaConsultaCitas](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/client/ui/VistaConsultaCitas.html) | solo lectura (médico: `cita:leer` sin `cita:escribir`): mis citas y detalle |

## Testing (método D33)

Medición real con `mvn -B -ntp clean verify` sobre la rama `b912554` (15/11/2026): **BUILD SUCCESS**,
**637 tests en el reactor, 0 saltados**, con Docker Engine 29.8.0 levantado (los 3 Testcontainers de
MySQL corren de verdad, lección D34/DEF-12). El **método D33** (clases de equivalencia + valor límite +
conjetura de errores compuestos con **pairwise**) se aplicó por segunda vez: la primera fue CDU16 (115
casos) y ahora **CDU12 con 172 casos**, generados desde su spec JSON con `python tools/pairwise.py` y
proyectados **tales cuales** a la plantilla de TC humanos con `python tools/tc_plantillas.py`.

| Módulo | CFG-04 → CFG-05 | Cobertura JaCoCo (líneas) |
|---|---|---|
| **`iso2-citas` (CDU12)** | 37 → **238** | **95,8 %** (puerta nueva ≥ 80 %) |
| `iso2-catalogo` | 33 → 139 (D33 de CDU16 ya sumado en el cierre de Iter1) | 97,5 % |
| `iso2-seguridad` | 33 → 36 | 96,0 % |
| `iso2-agendas` | — → 20 | 81,8 % |
| `iso2-solicitudes` | 24 → 27 | 88,0 % |
| `iso2-common` | 21 → 7 (solo contratos: sin puerta de cobertura) | 0,0 % |
| `iso2-server-app` | 60 → 90 | 88,3 % |
| `iso2-client-app` | 57 → 80 | 95,8 % (gate sobre `api` + `servicio`) |

**Clases probadas en `iso2-citas` (238):**

| Clase bajo prueba | Test | Casos | Qué se comprueba |
|---|---|---|---|
| **`CitaFacade` 1.1.0 (matriz TDOP, D33)** | [**`Cdu12MatrizTdopTest`**](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-citas/src/test/java/es/uclm/iso2/citas/tdop/Cdu12MatrizTdopTest.java) | **172** | las seis tablas TDOP generadas por pairwise: **A38** alta de cita (`POST /api/citas`), **B31** reprogramación, **C29** huecos libres (`GET /api/citas/huecos`), **D27** listado con filtros, **E34** operaciones de estado (confirmar/realizar/cancelar/detalle/lote de expiración) y **F13** conjetura de errores y rincones del contrato; spec en `docs/test/iter05/tdop-cdu12-espec.json` y evidencia en `docs/test/iter05/tdop-cdu12.md` |
| `CitaServicio` | `CitaServicioTest` | 30 | motor de huecos (franja, festivo CDU13, duración de la prueba), agendar de solicitud apta solo en `creada` y directa, anti-duplicado, `FUERA_DE_FRANJA` por profesional sin agenda, `PLAZO_CANCELACION`, precedencia de `TRANSICION_INVALIDA`, cancelar que libera hueco y reabre solicitud, y auditoría con hash encadenado verificable |
| `Cita.Estado` (máquina de estados) | `MaquinaEstadosCitasTest` | 15 | las 5 transiciones legales y las ilegales → 409, incluida `EXPIRADA` solo por lote |
| `CitaServicio` (concurrencia real, **D36**) | `ConcurrenciaCitasTest` | 5 | **dos hilos reales** peleando por el mismo hueco: uno gana (201) y el otro 409 `HUECO_OCUPADO`; el `@Version` + reintento y el `UNIQUE` de la BD deciden el duelo sin bloqueos mutuos ni hueco doble |
| `CitaControlador` | `CitaControladorTest` | 11 | MockMvc: 201 del alta, 200 de listado/huecos/detalle, 200 de las operaciones MINOR, 400 `DATOS_INVALIDOS` y los 404/409 con `ApiError` |
| arquitectura del módulo | `ArquitecturaCitasTest` | 4 | ArchUnit: `dominio` → `servicio` → `web` sin saltos, `web` no toca el repositorio, `common` no depende del módulo |
| `CitaFacade` (baseline) | `ContratoBaselineTest` | 1 | el baseline 1.0.0 sigue presente y sin tocar (D22) |

**En `iso2-server-app`** (30 nuevos sobre los 60 de CFG-04) la clase probada es la **API completa con
HTTP real + H2 en fichero + Flyway `V1.5.0`**: `CitasApiTest` ×18 — 401 `AUTENTICACION_REQUERIDA`, 403 por
permiso ausente y 200/403 según `cita:leer`/`cita:escribir` por rol, alta 201 con ocupación del hueco,
409 `CONFLICTO_HUECO_OCUPADO` y `CONFLICTO_FUERA_DE_FRANJA`, ciclo confirmar→realizar, cancelar que
libera el hueco y reapertura la solicitud (visible por la API de solicitudes), 409
`CONFLICTO_TRANSICION_INVALIDA`, 404 `CITA_NO_ENCONTRADA` y el lote `expirar-vencidas`. Además, la puerta
D34: `PersistenciaMysqlTestcontainersTest` ×3 contra `mysql:8.4` real (con Docker arriba **no se salta
ninguno**, el falso verde de DEF-12 vigilado).

**En `iso2-client-app`** (23 nuevos) las clases probadas son `ApiClienteCitas` con
`ApiClienteCitasTest` ×13 (**servidor HTTP real en puerto efímero, sin mocks**: huecos, agendar,
confirmar, reprogramar, cancelar, listado y detalle, y los errores traducidos a `ApiException`) y
`NavegacionPorRol` con las filas nuevas de `NavegacionPorRolTest` (×36 en total: la sección de citas
aparece o no según el permiso que devuelve el servidor).

**JaCoCo (D24):** puerta nueva `jacoco.line.min=0,80` en `iso2-citas` (95,8 % real); el resto de módulos
mantiene los umbrales de CFG-04.

**Testeo humano (D28):** plantilla de **TC de CDU12** en
[`docs/tc/cdu12-tc-humanos.md`](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/docs/tc/cdu12-tc-humanos.md)
con los **172 casos TDOP generados** (tablas A–F, los mismos que ejecuta `Cdu12MatrizTdopTest`) más la
preparación del entorno; pendiente de que Ismael lo ejecute sobre el sistema en marcha tras la fusión.

## Puertas de CFG-05

- Técnicas: CI en verde sobre el PR #42 (job `construir`, 2m23s; fusionado con esa CI) y sobre el PR de
  cierre #43, `mvn -B -ntp clean verify` con **637
  tests y 0 saltados** incluyendo los 3 Testcontainers de MySQL (D34), JaCoCo ≥ 80 % en `iso2-citas`,
  Javadoc agregado publicado en GitHub Pages (D32) y métrica de defectos **D37** actualizada en
  `TASADEFECTOS.md` al cierre (Iter5 cierra **sin defectos nuevos**: solo el F2 ya conocido DEF-13).
- Humanas: **TC de CDU12** (D28) — plantilla con los 172 casos entregada, ejecución pendiente por Ismael.
- Flujo: issue #40 abierta por Ismael → **diseño antes que código** (los 4 `.puml` en `a7b88e8`, D31) →
  módulo `iso2-citas` + migraciones + ripple solicitudes → RBAC + `CitasApiTest` → parte b del contrato
  (cliente) → **PR #42 fusionado por Ismael (merge `08a7ed8`, 14/11) y #40 cerrada a mano** (D29) →
  **matriz D33 de 172 casos** (`b912554`, pusheada justo tras el merge) → **PR de cierre #43** con la
  matriz + `TASADEFECTOS.md` + `STATUS.md` → **fusión de Ismael + tag `cfg-iter05` sobre esa fusión**.

[← Wiki](Home)

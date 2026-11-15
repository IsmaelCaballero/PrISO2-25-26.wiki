# Iter6 · CFG-06 — CDU19: Integración con sistemas externos (spike de interoperabilidad)

**CDU:** CDU19 (RF19) · **Configuración:** CFG-06 · **Rama:** `feature/iter06-cdu19-integracion`
(sus commits van sobre `develop`, `cbb1901`; la lista completa de commits la da el propio PR) ·
**PR:** [#45](https://github.com/IsmaelCaballero/PrISO2-25-26/pull/45)
**abierto como borrador** hacia `develop` (`Ref: #44`, **sin `Closes`**: lo fusiona Ismael, D29) ·
**Issue:** #44, **abierta** · **Tag previsto:** `cfg-iter06` (sobre la fusión del #45) ·
**Hito:** `v0.2.0-alpha` se materializa publicando `release/R1` → `main` (D30), no en esta rama ·
**Sesiones:** 21, 22 y 23 · **Fecha:** 15/11/2026

La CDU19 conecta ISO2 con cuatro sistemas externos: **IdP** (SSO), **HCE** (historia clínica),
**RIS** y **PACS**. En `develop` **no hay IdP, HCE ni RIS/PACS reales contra los que pinchar**, así que
la iteración se aborda como **spike de integraciones**: el módulo `iso2-integracion` implementa los
puertos con **adaptadores simulados** cuya política de fallos es **mutable desde la API** (modo,
latencia, tiempo de espera y reintentos) para poder ejecutar los TC de modo degradado
(`CAIDO` / `LENTO` / `LENTO_TIMEOUT`) y para probar la **idempotencia** de la sincronización con
huella SHA-256. El veredicto y los hallazgos están en
[`docs/informes/spike-cdu19.md`](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/docs/informes/spike-cdu19.md):
**SSO y sincronización son viables sobre los adaptadores simulados; el riesgo queda en el adaptador
real**, y la decisión de protocolo es **FHIR STU3 en JSON sobre la REST existente** (descartado
HL7v2/MLLP, y PACS encaminado a **DICOMweb `qido-rs` / `wado-rs`** sin visor DICOM propio en Iter16).

## Componentes que cambian

| Componente | Versión | Trabajo realizado |
|---|---|---|
| `iso2-common` | **1.1.0** (MINOR, D23) | `InteropFacade`: baseline 1.0.0 congelado (`importarEstudio(String)` + `EstudioDTO`) y extensión con `autenticarSso` / `sincronizarHistoriaClinica` / `pingRis` / `pingPacs` / `pingSistema` / `estadoSistemas` / `estadoAuditoriaIntegracion`, sus records (`CredencialesSsoDTO`, `SesionSsoDTO`, `HistoriaSincronizadaDTO`, `EstadoSistemaDTO`, `AuditoriaIntegracionDTO`, `EslabonAuditoriaDTO`, `RegistroHistoriaDTO`) y las excepciones `CredencialesInvalidasException`, `HistoriaNoEncontradaException`, `EstudioNoEncontradoException`, `SistemaNoEncontradoException` y `SistemaExternoException` (con su enum `Fallo`) |
| `iso2-integracion` | nuevo como CDU, **1.1.0-SNAPSHOT** (elevado de baseline a CDU en CFG-06, D23) | seis paquetes: `dominio` puro (política de simulación, historia con huella, auditoría hash-chain **en memoria**), `puerto` (`SsoPort`, `HcePort`, `RisPort`, `PacsPort`, `SistemaImagenPort`), `adaptador` (los cuatro simulados, compartiendo el `RegistroSimulacion`), `servicio`, `web` y `configuracion` — **203 tests**, JaCoCo **96,5 % líneas** con puerta `0,70` |
| `iso2-seguridad` | sin cambio de versión | `Permiso.INTEGRACION_LEER` e `INTEGRACION_ESCRIBIR` en la matriz; **ningún rol de trabajo los recibe** porque el `EnumSet.allOf(Permiso.class)` del `ADMINISTRADOR` ya los cubre → la API de integración es **solo administrativa** |
| `iso2-server-app` | **0.2.0-SNAPSHOT** (tren de release Iter6, hito `v0.2.0-alpha`) | pin del módulo en el pom (antes `iso2-integracion` estaba anclado al baseline 1.0.0), reglas `/api/integracion/**` → `hasRole("ADMINISTRADOR")` en `ConfigSeguridad`, y bloque `iso2.integracion` en los `application.yml` (principal y test: latencia 5 ms y espera 300 ms para no alargar los tests). **Sin migración Flyway**: el spike no persiste, y el hueco `V1.6.0` queda libre para el CDU19 real |
| `iso2-client-app` | **0.2.0-SNAPSHOT** | solo sube de versión para resolver el pin del servidor; **no hay pantalla de monitor** en develop (queda para la línea 1.1.0 de `release/R1` junto al CDU19 real) |

## Diagramas (PlantUML, D31)

Fuentes en [`docs/modelo/iter06`](https://github.com/IsmaelCaballero/PrISO2-25-26/tree/develop/docs/modelo/iter06)
(`.puml` + `.png` versionados, commiteados **antes** del código Java con `db075c0`; bajo cada diagrama
del README hay enlace al PNG a tamaño completo). Se renderizan con
`java -DPLANTUML_LIMIT_SIZE=16384 -jar tools/plantuml.jar -tpng docs/modelo/iter06/cdu19-*.puml`).

**Casos de uso** — administrador (único rol con `integracion:leer`/`integracion:escribir`) y
sistemas externos como actores: UC19.1/UC19.2 login SSO contra el IdP, UC19.3 sincronizar la historia
externa con UC19.4 reutilización idempotente y UC19.5 detección de cambio por huella, UC19.6 ping de
un sistema, UC19.7 importar la cabecera del baseline, UC19.8/UC19.9 auditoría encadenada,
UC19.10 cambio de simulación, UC19.11 tiempos de espera y reintentos y UC19.12 modo degradado, todos
con `<<include>>` de CDU17.

<img src="https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter06-cdu19-casos-uso.png" alt="CDU19 casos de uso" width="680"/>

[Ver a tamaño completo](https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter06-cdu19-casos-uso.png)

**Clases de análisis** — conceptos del dominio: sistema externo con su política de simulación, sesión
SSO (que **no** sustituye al JWT de CDU17), paciente externo, historia clínica externa con huella
SHA-256, instantánea sincronizada (reutilizar o actualizar), estudio del baseline 1.0.0, registro de
auditoría enlazado y motor de integración.

<img src="https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter06-cdu19-clases-analisis.png" alt="CDU19 clases de analisis" width="680"/>

[Ver a tamaño completo](https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter06-cdu19-clases-analisis.png)

**Clases de diseño** — implementación real 1.1.0: `InteropFacade` + DTOs, `iso2-integracion` en seis
capas con la auditoría **en memoria** (sin Flyway), adaptadores simulados compartiendo el
`RegistroSimulacion`, `IntegracionControlador` + `IntegracionManejadorErrores`, `SimulacionControlador`
y el ensamblado RBAC en `iso2-server-app` 0.2.0-SNAPSHOT.

<img src="https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter06-cdu19-clases-diseno.png" alt="CDU19 clases de diseno" width="1000"/>

[Ver a tamaño completo](https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter06-cdu19-clases-diseno.png)

**Secuencia** — flujos reales de los TC: login SSO feliz y 401 `CREDENCIALES_INVALIDAS`, IdP `CAIDO`
ganando a la credencial (503 antes que 401), primera sincronización y re-sincronización con
`reutilizado=true`, paciente rotativo (huella nueva) y desconocido (404 `HISTORIA_NO_ENCONTRADA`), ping
degradado que responde **200 con `disponible=false`** (nunca 5xx), importar estudio del baseline,
`POST /api/integracion/simulacion` con el token de setup de los CSV TDOP, la cadena de auditoría y los
403/401 de la matriz.

<img src="https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter06-cdu19-secuencia.png" alt="CDU19 secuencia" width="900"/>

[Ver a tamaño completo](https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter06-cdu19-secuencia.png)

## API y RBAC reales

`IntegracionControlador` (`/api/integracion`) y `SimulacionControlador` (`/api/integracion/simulacion`)
publican **7 endpoints**, todos bajo `hasRole("ADMINISTRADOR")` (anon → 401 por el filtro JWT de CDU17,
resto de roles → 403):

| Método y ruta | Devuelve | Códigos |
|---|---|---|
| `POST /api/integracion/sso/login` | `SesionSsoDTO` (sujeto, rol externo, caducidad) | 200 · 400 `DATOS_INVALIDOS` · 401 `CREDENCIALES_INVALIDAS` · 503 `SISTEMA_NO_DISPONIBLE` / `SISTEMA_TIEMPO_SUPERADO` |
| `POST /api/integracion/historias/{pacienteExternoId}/sincronizar` | `HistoriaSincronizadaDTO` con `huella` y `reutilizado` | 200 · 404 `HISTORIA_NO_ENCONTRADA` · 503 |
| `GET /api/integracion/sistemas` | 4 estados en orden SSO, HCE, RIS, PACS | 200 |
| `GET /api/integracion/sistemas/{sistema}/ping` | `EstadoSistemaDTO` (`pingRis`/`pingPacs` salen por aquí) | 200 con `disponible=false` si está caído · 404 `SISTEMA_NO_ENCONTRADO` |
| `GET /api/integracion/estudios/{accessionNumber}` | `EstudioDTO` del baseline 1.0.0 | 200 · 404 `ESTUDIO_NO_ENCONTRADO` |
| `GET /api/integracion/auditoria` | `AuditoriaIntegracionDTO` con `cadenaIntegra` | 200 |
| `GET` / `POST /api/integracion/simulacion` | política de simulación (setup `SIM-*` con token) | 200 · 400 `DATOS_INVALIDOS` |

Códigos fijados en el diseño: 200, 400 `DATOS_INVALIDOS`, 401 `CREDENCIALES_INVALIDAS`, 404
`HISTORIA_NO_ENCONTRADA` / `ESTUDIO_NO_ENCONTRADO` / `SISTEMA_NO_ENCONTRADO`, 415
`CONTENIDO_NO_ACEPTADO` (D35), 503 `SISTEMA_NO_DISPONIBLE` / `SISTEMA_TIEMPO_SUPERADO`, 403 por matriz
y 401 anónimo.

## Clases creadas (Javadoc)

Cada nombre enlaza a su ficha de Javadoc de la **última compilación de `develop`** (regla D32). Como el
PR #45 aún no está fusionado, las fichas del módulo `iso2-integracion` **aún no están publicadas**; se
enlaza al fuente del repo mientras, y el enlace Javadoc queda marcado.

| Clase | Rol |
|---|---|
| [InteropFacade](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/integracion/InteropFacade.html) | contrato CDU19 1.1.0: baseline 1.0.0 congelado + SSO, sincronización idempotente, ping de sistemas y auditoría encadenada, con sus records anidados ([EstudioDTO](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/integracion/InteropFacade.EstudioDTO.html) y los nuevos `SesionSsoDTO`, `HistoriaSincronizadaDTO`, `EstadoSistemaDTO`, `AuditoriaIntegracionDTO`…) |
| [SistemaExterno](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-integracion/src/main/java/es/uclm/iso2/integracion/dominio/SistemaExterno.java) · [ModoSimulacion](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-integracion/src/main/java/es/uclm/iso2/integracion/dominio/ModoSimulacion.java) · [PoliticaSimulacion](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-integracion/src/main/java/es/uclm/iso2/integracion/dominio/PoliticaSimulacion.java) · [EstadoSistema](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-integracion/src/main/java/es/uclm/iso2/integracion/dominio/EstadoSistema.java) | dominio puro: los cuatro sistemas, los modos `NORMAL` / `LENTO` / `LENTO_TIMEOUT` / `CAIDO` y su política (latencia, espera, reintentos) |
| [HistoriaExterna](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-integracion/src/main/java/es/uclm/iso2/integracion/dominio/HistoriaExterna.java) · [RegistroHistoria](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-integracion/src/main/java/es/uclm/iso2/integracion/dominio/RegistroHistoria.java) · [HuellaContenido](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-integracion/src/main/java/es/uclm/iso2/integracion/dominio/HuellaContenido.java) | historia externa ordenada canónicamente y su **huella SHA-256**, que es lo que decide reutilizar o actualizar |
| [AuditoriaIntegracion](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-integracion/src/main/java/es/uclm/iso2/integracion/dominio/AuditoriaIntegracion.java) · [EslabonAuditoria](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-integracion/src/main/java/es/uclm/iso2/integracion/dominio/EslabonAuditoria.java) | cadena de auditoría con hash encadenado y genezis, **en memoria** (mismo patrón que catálogo, agendas y citas, sin JPA) |
| [RegistroSimulacion](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-integracion/src/main/java/es/uclm/iso2/integracion/dominio/RegistroSimulacion.java) · [SetupSimulacion](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-integracion/src/main/java/es/uclm/iso2/integracion/dominio/SetupSimulacion.java) | estado mutable de la simulación y los setups nombrados de los CSV TDOP (`SIM-HCE-CAIDO-5-50-0`, con token de setup) |
| [SsoPort](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-integracion/src/main/java/es/uclm/iso2/integracion/puerto/SsoPort.java) · [HcePort](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-integracion/src/main/java/es/uclm/iso2/integracion/puerto/HcePort.java) · [RisPort](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-integracion/src/main/java/es/uclm/iso2/integracion/puerto/RisPort.java) · [PacsPort](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-integracion/src/main/java/es/uclm/iso2/integracion/puerto/PacsPort.java) · [SistemaImagenPort](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-integracion/src/main/java/es/uclm/iso2/integracion/puerto/SistemaImagenPort.java) | la frontera: si mañana hay IdP/HCE/RIS/PACS reales se sustituye el adaptador sin tocar servicio ni contrato |
| [AdaptadorSimulado](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-integracion/src/main/java/es/uclm/iso2/integracion/adaptador/AdaptadorSimulado.java) | base común de los cuatro: `proteger()` aplica reintentos, latencia y tiempo superado según la política (y aquí está el hallazgo H1: evalúa la **política antes que la petición**) |
| [SsoAdaptadorSimulado](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-integracion/src/main/java/es/uclm/iso2/integracion/adaptador/SsoAdaptadorSimulado.java) · [HceAdaptadorSimulado](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-integracion/src/main/java/es/uclm/iso2/integracion/adaptador/HceAdaptadorSimulado.java) · [RisAdaptadorSimulado](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-integracion/src/main/java/es/uclm/iso2/integracion/adaptador/RisAdaptadorSimulado.java) · [PacsAdaptadorSimulado](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-integracion/src/main/java/es/uclm/iso2/integracion/adaptador/PacsAdaptadorSimulado.java) | los cuatro externos simulados (semillas: IdP `idp-admin`/`idp-pass` con rol externo `radiologia` y caducidad 1 h; HCE `api-paciente-ok` y `api-paciente-rotativo`; RIS `ACC-0001`…`ACC-0004`) |
| [IntegracionServicio](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-integracion/src/main/java/es/uclm/iso2/integracion/servicio/IntegracionServicio.java) | caso de uso: implementa `InteropFacade`, aplica la idempotencia con `InstantaneaHistoria` y escribe la auditoría |
| [IntegracionControlador](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-integracion/src/main/java/es/uclm/iso2/integracion/web/IntegracionControlador.java) · [SimulacionControlador](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-integracion/src/main/java/es/uclm/iso2/integracion/web/SimulacionControlador.java) · [IntegracionManejadorErrores](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-integracion/src/main/java/es/uclm/iso2/integracion/web/IntegracionManejadorErrores.java) | REST de los 7 endpoints + advice con los códigos estables |
| [IntegracionProperties](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-integracion/src/main/java/es/uclm/iso2/integracion/configuracion/IntegracionProperties.java) · [IntegracionConfiguracion](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/iso2-integracion/src/main/java/es/uclm/iso2/integracion/configuracion/IntegracionConfiguracion.java) | binding de `iso2.integracion.*` por constructor (con `@EnableConfigurationProperties`) y el cableado de puertos/adaptadores |
| [Permiso](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/seguridad/dominio/Permiso.html) | `integracion:leer` / `integracion:escribir`, en la matriz solo cubiertos por `EnumSet.allOf` del `ADMINISTRADOR` |

## Testing

Medición real con `mvn -B -ntp verify` sobre `2388b7e`: **BUILD SUCCESS**, **839 tests** en el reactor
(14 módulos, 13 con tests), **0 fallos / 0 errores / 0 omitidos** y **13 puertas JaCoCo verdes**.

> **Aviso de metodología (D34):** el `jacoco.csv` **solo lo escribe la fase `verify`** — en el pom padre
> están enlazados `report` y `check` a `verify`. Leyéndolo tras un `mvn test` salen cifras caducadas: así
> es como el **88,2 %** se había quedado clavado en `STATUS.md` cuando lo real era **96,5 %**.

| Módulo | Tests | Cobertura JaCoCo (líneas) |
|---|---|---|
| **`iso2-integracion` (nuevo como CDU)** | **203** | **96,5 %** (361/374) · ramas **78,4 %** (134/171) · puerta `jacoco.line.min=0,70` |
| `iso2-citas` | 238 | (sin cambio en CFG-06) |
| `iso2-catalogo` | 139 | (sin cambio) |
| **`iso2-server-app`** | 90 | ensamblado: `iso2-integracion` 1.1.0-SNAPSHOT en el pom |
| `iso2-solicitudes` | 27 | (CFG-04) |
| `iso2-seguridad` | 36 | matriz RBAC ampliada con los dos permisos |
| `iso2-client-app` | 80 | sin cambios de código (0.2.0-SNAPSHOT) |
| `iso2-agendas` | 20 | (CFG-03) |
| `iso2-common` | 2 | contrato `InteropFacade` 1.1.0 |
| `iso2-comunicacion` / `iso2-informes` / `iso2-pacientes` / `iso2-reporting` | 1 cada uno | baselines (sin trabajo en Iter6) |

### Clases probadas en `iso2-integracion` (Surefire, 203 casos)

| Clase bajo prueba | Test | Casos | Qué se comprueba |
|---|---|---|---|
| **matriz TDOP de la CDU19** | **`Cdu19MatrizTdopTest`** | **126** | **la clase probada de CFG-06**: 126 filas leídas de 17 CSV generados con `tools/pairwise.py` (D33/D34) y ejecutadas por **MockMvc contra una app mínima** (`@SpringBootTest(classes = Cdu19MatrizTdopTest.ConfigTdopWeb.class)` + `@AutoConfigureMockMvc`, con un `@SpringBootConfiguration` anidado y `@ComponentScan("es.uclm.iso2.integracion")`) → estados HTTP de la spec `tdop/cdu19-esperados.csv` |
| `IntegracionServicio` | `IntegracionServicioTest` | 20 | huella estable y `reutilizado=true` al repetir, paciente rotativo que cambia la huella, desconocido → 404, precedencia **503 > 401** con IdP caído, ping degradado que nunca lanza, orden SSO/HCE/RIS/PACS y asientos de auditoría |
| `AdaptadorSimulado` | `AdaptadorSimuladoTest` | 15 | los cuatro modos, reintentos que acaban en `SISTEMA_TIEMPO_SUPERADO`, latencia observada y `LENTO` sin cortar |
| `IntegracionControlador` | `IntegracionControladorTest` | 13 | MockMvc: 200 de login/sincronizar/ping/estudios/auditoría, 400 `DATOS_INVALIDOS`, 401 `CREDENCIALES_INVALIDAS`, 404 `HISTORIA_NO_ENCONTRADA` / `ESTUDIO_NO_ENCONTRADO` / `SISTEMA_NO_ENCONTRADO`, 415 `CONTENIDO_NO_ACEPTADO` y 503 con `SISTEMA_NO_DISPONIBLE` / `SISTEMA_TIEMPO_SUPERADO` |
| `SimulacionControlador` | `SimulacionControladorTest` | 8 | `GET`/`POST /api/integracion/simulacion`, token de setup, modos y cifras inválidas → 400 |
| `AuditoriaIntegracion` | `AuditoriaIntegracionTest` | 6 | genezis, encadenado SHA-256, `cadenaIntegra` y detección de eslabón manipulado |
| `RegistroSimulacion` | `RegistroSimulacionTest` | 4 | política mutable compartida por los adaptadores |
| `SetupSimulacion` | `SetupSimulacionTest` | 4 | los setups nombrados de los CSV (`SIM-HCE-CAIDO-5-50-0`…) |
| arquitectura del módulo | `ArquitecturaIntegracionTest` | 6 | ArchUnit: `dominio` puro sin Spring ni JPA, `servicio` solo ve puertos y dominio, `web` solo ve `InteropFacade` y `RegistroSimulacion` (**nunca `adaptador`**), `common` no depende del módulo |
| `InteropFacade` (contrato) | `ContratoBaselineTest` | 1 | el baseline 1.0.0 (`importarEstudio` + `EstudioDTO`) sigue presente e intacto (D22) |

### La matriz TDOP (D33/D34)

Evidencia en [`docs/test/iter06/`](https://github.com/IsmaelCaballero/PrISO2-25-26/tree/develop/docs/test/iter06):
`tdop-cdu19-espec.json` con **8 tablas A–H** y **126 casos**, los **17 CSV** (separados por `;`, también
versionados en `iso2-integracion/src/test/resources/tdop/` para que los lea el test) y el informe
autogenerado `tdop-cdu19.md`. Se regeneran con `python tools/pairwise.py docs/test/iter06/tdop-cdu19-espec.json`
(los ids son posicionales, por eso la fila nueva **E17** queda al final).

| Tabla | Qué cubre |
|---|---|
| A | login SSO: feliz, credenciales vacías/malas → 401 y **503 con IdP caído ganando al 401** |
| B | idempotencia de la sincronización (`B01`–`B07`): `OK` / `OK_ACTUALIZADA` rotativa, y `B04`/`B05` cerrando en **503** (hallazgo D-01/H2: con HCE caído **no se sirve la copia local**) |
| F | `POST /api/integracion/simulacion`: modo `DESCONOCIDO` o ausente y cifras negativas o ausentes → 400 `DATOS_INVALIDOS` (`MAX_VALUE` con `NORMAL` sí es válido) |
| E | ping y sistemas: `E01`–`E09` OK, `E10`/`E12` → `RUTA_INEXISTENTE`, `E11`/`E17` → `SISTEMA_NO_ENCONTRADO`, `E13`/`E14` sistemas, `E15`/`E16` auditoría |
| G | RBAC por rol: solo `ADMINISTRADOR` pasa, los demás 403 y el anónimo 401 |
| C/D/H | estudios del baseline, auditoría encadenada y trazas de las combinaciones pairwise |

### Puertas de CFG-06

- **Técnicas:** CI `mvn -B verify javadoc:javadoc`, puerta JaCoCo `0,70` en `iso2-integracion` (96,5 %
  real), **126 casos TDOP** ejecutados por `Cdu19MatrizTdopTest`, 6 reglas ArchUnit y Javadoc agregado
  publicado en GitHub Pages (D32).
- **Humanas (D28):** plantilla de **TC de CDU19** en
  [`docs/tc/cdu19-tc-humanos.md`](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/docs/tc/cdu19-tc-humanos.md)
  — **TC19-01 a TC19-09** más el bloque TDOP de 126 filas proyectado con `tools/tc_plantillas.py`;
  pendientes de ejecutar por Ismael sobre el sistema en marcha.
- **Flujo:** issue #44 → **diseño antes que código** (los `.puml` de `db075c0` son el contrato interno,
  D31) → módulo y pruebas → matriz TDOP en verde (`c104d78`) → TC humanos proyectados (`ec7f228`) →
  **informe de spike** (`2388b7e`) → **PR #45** (borrador, `Ref: #44`, **sin `Closes`**) → fusión y cierre
  de la issue por Ismael (D29) → tag `cfg-iter06`, y el hito `v0.2.0-alpha` publicando
  **`release/R1` → `main`** (D30), no en esta rama.

### Hallazgos del spike que cambian comportamiento

- **H1 / D-h1:** `AdaptadorSimulado.proteger()` evalúa la **política antes que la petición**, así que el
  **503 gana a 400/401/404** y los estados de error de petición no son observables con el sistema caído.
- **H2 / D-01:** `IntegracionServicio.sincronizarHistoriaClinica()` consulta el HCE **antes** que a sus
  `snapshots`, por lo que con HCE caído **no se sirve la copia local** (por eso `B04`/`B05` cierran en 503).
- El informe documenta **15 hallazgos** y la deuda **D-01…D-07** (registro en la Deuda 24 de `STATUS.md`):
  cliente HTTP real (D-04), canjear la sesión SSO por el JWT de CDU17 (D-03), regresión de modo degradado
  en `iso2-server-app` (D-05, hoy solo TC19-04 manual, **ningún test del server toca `/api/integracion`**),
  auditoría persistente (D-06) y `HuellaContenido` 2/4 + `IntegracionProperties.SistemaOverride` 0/1 sin
  cubrir (D-07).

[← Wiki](Home)

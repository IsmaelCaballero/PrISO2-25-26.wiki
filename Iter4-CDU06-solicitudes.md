# Iter4 · CFG-04 — CDU06: Solitud de pruebas (solicitudes y prescripciones)

**CDU:** CDU06 (RF06) · **Configuración:** CFG-04 · **Rama:** `feature/iter04-cdu06-solicitudes` ·
**PR:** [#31](https://github.com/IsmaelCaballero/PrISO2-25-26/pull/31) (fusionado, merge `a3fe109`) ·
**Docs de cierre:** [PR #32](https://github.com/IsmaelCaballero/PrISO2-25-26/pull/32) (merge `3b02718`) ·
**Tag:** `cfg-iter04` · **Issue:** #27 · **Sesiones:** 14 y 15 · **Fecha:** 08/11/2026

Un médico prescribe una prueba a un paciente y nace una **solicitud** con identificador UUID,
prioridad clínica, origen, estado del ciclo de vida (`creada → citada → realizada → informada`, con
`cancelada`) y **huella SHA-256 canónica** que sella autor e instante (no repudio, RF06.2). El médico
consulta su historial y la traza de integridad; **la misma prueba no puede volver a prescribirse al
mismo paciente mientras haya una solicitud activa de ese médico** (RF06.3). La prueba prescrita debe
existir y estar **activa** en el catálogo de CDU16.

## Componentes que cambian

| Componente | Versión | Trabajo realizado |
|---|---|---|
| `iso2-common` | 1.1.0 (minor) | `SolicitudFacade` congelada en su baseline (`crear`/`buscar`) y ampliada con `prescribir` / `listarPorMedico` / `detalle` / `trazable` y los records `SolicitudPrescripcionDTO` (valida los obligatorios de RF06.1 en el constructor compacto) y `TrazabilidadSolicitudDTO`; enums `Prioridad` y `SolicitudConflictoException.Conflicto` (D14/D26) |
| `iso2-solicitudes` | nuevo, **1.1.0** | dominio `Solicitud` con huella SHA-256 calculada sobre el canónico y `creadaEn` en `TIMESTAMP(6)` (micros, sin colisiones), repositorio JPA con el busca-duplicados por estados activos, `SolicitudServicio` (caso de uso, reloj inyectable), `SolicitudControlador` REST y advice con códigos estables — 24 tests, JaCoCo 87,2 % |
| `iso2-server-app` | **0.1.4-SNAPSHOT** (la versión sube a 0.1.5 en CFG-05) | Flyway `V1.4.0__cdu06_solicitudes.sql` (tabla `solicitud`, índices por médico/paciente/prueba y semillas `SEM-RX-TORAX` / `SEM-RM-RODILLA`); RBAC por permisos; **el autor se toma del claim `sub` del JWT**, nunca del cuerpo JSON |
| `iso2-client-app` | 0.1.4 → **0.1.5** | `ApiClienteSolicitudes` (envía 5 campos, sin autor) + `VistaSolicitudesMedico` (prescribir, historial, ver no repudio) y `VistaConsultaSolicitudes` (solo lectura para recepcionista); navegación por rol extendida |
| `iso2-seguridad` | sin cambio de código | matriz RBAC con `solicitud:leer` y `solicitud:escribir` usada por la puerta de seguridad y por el menú del cliente |

## Diagramas (PlantUML, D31)

Fuentes en [`docs/modelo/iter04`](https://github.com/IsmaelCaballero/PrISO2-25-26/tree/develop/docs/modelo/iter04)
(`.puml` + `.png` versionados; bajo cada diagrama del README hay enlace al PNG a tamaño completo).

**Casos de uso** — médico (escribe y consulta su historial), recepcionista/administrador (consultan);
UC06.1 prescribir, UC06.2 consultar historial/detalle, UC06.3 verificar no repudio, con
`<<include>>` de validación del catálogo y de comprobación anti-duplicado.

<img src="https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter04-cdu06-casos-uso.png" alt="CDU06 casos de uso" width="620"/>

[Ver a tamaño completo](https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter04-cdu06-casos-uso.png)

**Secuencia** — prescripción: autenticación (autor desde el token), validación de campos,
comprobación de la prueba en el catálogo, anti-duplicado por estados activos, sellado de la huella y
`alt` por 409 de duplicado / prueba no disponible.

<img src="https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter04-cdu06-secuencia.png" alt="CDU06 secuencia" width="620"/>

[Ver a tamaño completo](https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter04-cdu06-secuencia.png)

**Clases de análisis** — conceptos del dominio: solicitud, prescripción, prioridad, origen, estado del
ciclo de vida, autor y huella de no repudio.

<img src="https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter04-cdu06-clases-analisis.png" alt="CDU06 clases de analisis" width="620"/>

[Ver a tamaño completo](https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter04-cdu06-clases-analisis.png)

**Clases de diseño** — implementación real 1.1.0: `SolicitudFacade` + DTOs, entidad con huella
canónica, repositorio, servicio, controlador, advice y cliente JavaFX.

<img src="https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter04-cdu06-clases-diseno.png" alt="CDU06 clases de diseno" width="900"/>

[Ver a tamaño completo](https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter04-cdu06-clases-diseno.png)

## Clases creadas (Javadoc)

Cada nombre enlaza a su ficha de Javadoc de la **última compilación de `develop`** (regla D32); el
estado exacto de CFG-04 es el del tag `cfg-iter04`.

| Clase | Rol |
|---|---|
| [SolicitudFacade](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/solicitudes/SolicitudFacade.html) | contrato CDU06: baseline congelado + `prescribir` / `listarPorMedico` / `detalle` / `trazable`, con los records `SolicitudDTO`, `SolicitudNuevaDTO`, `SolicitudPrescripcionDTO` y `TrazabilidadSolicitudDTO` |
| [Prioridad](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/solicitudes/Prioridad.html) | `ORDINARIA` / `PREFERENTE` / `URGENTE` con `desdeNombre` (texto desconocido → 400) |
| [SolicitudNoEncontradaException](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/solicitudes/SolicitudNoEncontradaException.html) · [SolicitudConflictoException](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/solicitudes/SolicitudConflictoException.html) | excepciones del contrato (→ 404 / 409, con el enum `Conflicto`: `DUPLICADA`, `PRUEBA_NO_DISPONIBLE`) |
| [Solicitud](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/solicitudes/dominio/Solicitud.html) | entidad JPA: UUID funcional, `creadaEn` con micros, huella SHA-256 del canónico y `trazaIntegra()` para recalcularla |
| [Solicitud.Estado](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/solicitudes/dominio/Solicitud.Estado.html) | `CREADA` / `CITADA` / `REALIZADA` / `INFORMADA` / `CANCELADA`; los cuatro primeros son «activos» a efectos de RF06.3 |
| [SolicitudRepositorio](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/solicitudes/repositorio/SolicitudRepositorio.html) | Spring Data JPA: `existsBy…AndEstadoIn` (anti-duplicado) y `findByMedicoIdOrderByCreadaEnDesc` (historial) |
| [SolicitudServicio](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/solicitudes/servicio/SolicitudServicio.html) | caso de uso con reloj inyectable: valida catálogo, anti-duplicado y sella la huella; el baseline `crear` delega en `prescribir` |
| [SolicitudControlador](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/solicitudes/web/SolicitudControlador.html) | REST `POST /api/solicitudes`, `GET /api/solicitudes/mias`, `GET /{id}`, `GET /{id}/integridad`; el autor sale del `Principal` del JWT |
| [SolicitudManejadorErrores](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/solicitudes/web/SolicitudManejadorErrores.html) | `@RestControllerAdvice` → 400 `DATOS_INVALIDOS`, 404 `SOLICITUD_NO_ENCONTRADA`, 409 `CONFLICTO_SOLICITUD_DUPLICADA` / `CONFLICTO_PRUEBA_NO_DISPONIBLE`, 500 `ERROR_INTERNO` |
| [Permiso](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/seguridad/dominio/Permiso.html) | `solicitud:leer` / `solicitud:escribir` de la matriz RBAC |
| [ApiClienteSolicitudes](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/client/api/ApiClienteSolicitudes.html) | capa no-UI del cliente: prescribir, historial, detalle e integridad (**sin enviar el autor**) |
| [VistaSolicitudesMedico](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/client/ui/VistaSolicitudesMedico.html) | pantalla del médico: *Prescribir prueba*, *Recargar historial*, *Ver no repudio de la seleccion* |
| [VistaConsultaSolicitudes](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/client/ui/VistaConsultaSolicitudes.html) | solo lectura (recepcionista: `solicitud:leer` sin `solicitud:escribir`): *Buscar solicitud*, *Verificar no repudio* |

## Testing

Medición real con `mvn -B -ntp verify` sobre `a3fe109`: **BUILD SUCCESS**, **229 tests** en el
reactor. Clases probadas y nº de casos por clase (Surefire):

| Módulo | CFG-03 → CFG-04 | Cobertura JaCoCo (líneas) |
|---|---|---|
| `iso2-catalogo` | 33 → 33 | 96,5 % |
| `iso2-seguridad` | 33 → 33 | 100 % |
| `iso2-citas` | 37 → 37 | 90,9 % |
| `iso2-common` | 21 → 21 | 95,2 % |
| **`iso2-solicitudes` (nuevo)** | 1 → **24** | **87,2 %** (puerta ≥ 85 %) |
| **`iso2-server-app`** | 46 → **60** | 93,8 % |
| **`iso2-client-app`** | 37 → **57** | 79,9 % (gate sobre `api` + `servicio`) |

**Clases probadas en `iso2-solicitudes`:**

| Clase bajo prueba | Test | Casos | Qué se comprueba |
|---|---|---|---|
| `SolicitudServicio` | `SolicitudServicioTest` | 11 | campos obligatorios de RF06.1, prueba inexistente/desactivada → 409, anti-duplicado por estados activos y su excepción al pasar a `CANCELADA`, historial por médico ordenado, huella estable con reloj fijo y `trazaIntegra()` que detecta manipulación, baseline `crear` delegado en `prescribir` |
| `SolicitudControlador` | `SolicitudControladorTest` | 8 | MockMvc: 201 del alta (autor desde `Principal`), 200 de `/mias` y del detalle, 200 de `/integridad`, 400 por prioridad inválida y 404/409 con `ApiError` |
| arquitectura del módulo | `ArquitecturaSolicitudesTest` | 4 | ArchUnit: `dominio` → `servicio` → `web` sin saltos, `web` no toca el repositorio, `common` no depende del módulo |
| `SolicitudFacade` (contrato) | `ContratoBaselineTest` | 1 | el baseline 1.0.0 sigue presente y la fachada implementa el contrato |

**En `iso2-server-app`** (14 nuevos) la clase probada es la **API completa con HTTP real + H2 en
fichero + Flyway `V1.4.0`**: `SolicitudesApiTest` ×14 — 401 `AUTENTICACION_REQUERIDA` sin credencial,
403 `FORBIDDEN` por permiso ausente, 200 por los roles con `solicitud:leer`, 201 del alta con autor
tomado del token (aunque el JSON intente otro), 409 `CONFLICTO_PRUEBA_NO_DISPONIBLE` (código
inexistente y prueba desactivada), 409 `CONFLICTO_SOLICITUD_DUPLICADA` y su permiso tras cancelar,
400 `DATOS_INVALIDOS`, 404 `SOLICITUD_NO_ENCONTRADA` y la traza de integridad con huella de 64 hex.

**En `iso2-client-app`** (20 nuevos) las clases probadas son `ApiClienteSolicitudes` con
`ApiClienteSolicitudesTest` ×10 (**servidor HTTP real en puerto efímero, sin mocks**: los 5 campos
viajan sin autor y los errores se traducen a `ApiException`) y `NavegacionPorRol` con las filas
nuevas de `NavegacionPorRolTest` (×26 en total: la sección de solicitudes aparece o no según el
permiso que devuelve el servidor).

**JaCoCo (D24):** puerta nueva `jacoco.line.min=0,85` en `iso2-solicitudes` (87,2 % real); el resto
de módulos mantiene los umbrales de CFG-03.

**Testeo humano (D28):** plantilla de **TC de CDU06** en
[`docs/tc/cdu06-tc-humanos.md`](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/docs/tc/cdu06-tc-humanos.md)
(14 casos: TC06-01 a TC06-14), pendiente de que Ismael la rellene y ejecute sobre el sistema en
marcha.

## Puertas de CFG-04

- Técnicas: CI `mvn -B verify javadoc:javadoc` (PR #31, job `construir` en verde), JaCoCo ≥ 85 % en
  `iso2-solicitudes`, pruebas de seguridad/RBAC sobre HTTP real, Javadoc agregado publicado en
  GitHub Pages (D32).
- Humanas: **TC de CDU06** (D28) — plantilla entregada, ejecución pendiente por Ismael.
- Flujo: issue #27 en verde → Commits A/B/C → **diseño antes que código** (los `.puml` de `cce3af2`
  son la fuente de las invariantes) → PR #31 → fusión de Ismael → tag `cfg-iter04`.

[← Wiki](Home)

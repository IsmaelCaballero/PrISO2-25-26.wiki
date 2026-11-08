# Iter0 · CFG-00 — esqueleto Maven multi-módulo

**CDU:** ninguno (preparación de ingeniería de software) · **Configuración:** CFG-00 ·
**Rama:** `feature/iter00-cfg00` · **PR:** [#7](https://github.com/IsmaelCaballero/PrISO2-25-26/pull/7)
(fusionado, merge `641e72d`) · **Tag:** `cfg-iter00` · **Issue:** #6 (cerrada) · **Fecha:** 07/11/2026

No aporta funciones de paciente: deja el tronco preparado para que las 20 iteraciones siguientes
puedan crecer sin reescribir la arquitectura. Es la base sobre la que todas las versiones
siguientes son **aditivas** (regla D01).

## Componentes creados

| Componente | Versión inicial | Contenido |
|---|---|---|
| POM padre `es.uclm.iso2:iso2-parent` | 1.0.0 | reactor Maven (POM padre + 13 módulos), Java 21, Spring Boot 3.5.4, JavaFX 21.0.4, JUnit 5.11.3, AssertJ, Mockito, ArchUnit 1.3.0, H2, Flyway, JaCoCo, Javadoc, GitHub Actions |
| `iso2-common` | **1.0.0** | contratos entre módulos: las fachadas `PruebaCatalogoFacade`, `AgendaFacade`, `SolicitudFacade`, `CitaFacade`, `ComunicacionFacade`, `InformeFacade`, `InteropFacade`, `PacienteFacade`, `CuadroMandoFacade` y `AutenticacionFacade`, más `ApiError` y `Paginacion` en `common.shared`; un paquete por CDU futuro con su `package-info.java` |
| `iso2-catalogo`, `iso2-seguridad`, `iso2-agendas`, `iso2-solicitudes`, `iso2-citas`, `iso2-integracion`, `iso2-pacientes`, `iso2-comunicacion`, `iso2-informes`, `iso2-reporting` | **1.0.0** | módulos de negocio sin código: paquete + `package-info.java` describiendo el CDU que albergan y su plan de incrementos (el dominio de negocio aparece en la iteración de su CDU: Iter1 catálogo, Iter2 seguridad, Iter3 agendas, Iter4 solicitudes) |
| `iso2-server-app` | **0.1.0** | app Spring Boot vacía: base REST + H2 en memoria (la primera migración Flyway llega en Iter1: `V1.1.0__cdu16_catalogo.sql`) |
| `iso2-client-app` | **0.1.0** | app JavaFX vacía: clase de arranque `Iso2ClientApplication` |

## Infraestructura de configuración dejada en esta iteración

- Ramas `main` / `develop` con flujo GitLab simplificado y merges `--no-ff` (D13).
- CI GitHub Actions `construir`: `mvn -B -ntp verify javadoc:javadoc` en todo PR y en push a `main`/`develop`.
- Versionado semántico con regla de compatibilidad de contratos (D01) y trazabilidad commit→PR→issue→CDU/RF→CFG→tag (D02).
- Cesión de la puerta de casos de prueba al alumno (D24) y luego a TC humanos del CDU (D28).

## Diagramas

No hay: en CFG-00 todavía no hay CDU implementado que modelar. La primera documentación de
modelado (PlantUML) corresponde a la Iter1/CDU16 y está en
[`docs/modelo/iter01`](https://github.com/IsmaelCaballero/PrISO2-25-26/tree/develop/docs/modelo/iter01).

## Clases creadas (Javadoc)

El nombre de cada clase enlaza a su ficha de Javadoc de la **última compilación de `develop`**
(publicación en Pages, regla D32); el estado exacto de CFG-00 se ve en el tag `cfg-iter00`.
Las diez fachadas son el baseline 1.0.0 que sigue vigente (D01: solo se amplían por minor):

| Clase | Paquete | Rol |
|---|---|---|
| [PruebaCatalogoFacade](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/catalogo/PruebaCatalogoFacade.html) | `es.uclm.iso2.common.catalogo` | contrato CDU16 (ampliado en Iter1 a 1.1.0) |
| [AgendaFacade](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/agendas/AgendaFacade.html) | `…​.common.agendas` | contrato CDU13 (ampliado en Iter3 a 1.1.0) |
| [AutenticacionFacade](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/seguridad/AutenticacionFacade.html) | `…​.common.seguridad` | contrato CDU17 (implementado en Iter2) |
| [SolicitudFacade](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/solicitudes/SolicitudFacade.html) | `…​.common.solicitudes` | contrato CDU06 (se amplía en Iter4) |
| [CitaFacade](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/citas/CitaFacade.html) | `…​.common.citas` | contrato CDU07 (Iter5) |
| [PacienteFacade](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/pacientes/PacienteFacade.html) | `…​.common.pacientes` | contrato CDU14 (Iter12) |
| [ComunicacionFacade](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/comunicacion/ComunicacionFacade.html) | `…​.common.comunicacion` | contrato CDU08 (Iter7) |
| [InformeFacade](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/informes/InformeFacade.html) | `…​.common.informes` | contrato CDU09 (Iter8) |
| [InteropFacade](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/integracion/InteropFacade.html) | `…​.common.integracion` | contrato CDU04 (Iter19) |
| [CuadroMandoFacade](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/reporting/CuadroMandoFacade.html) | `…​.common.reporting` | contrato CDU15 (Iter16) |
| [ApiError](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/shared/ApiError.html) · [Paginacion](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/shared/Paginacion.html) | `…​.common.shared` | payload de error y paginación comunes a toda la API |
| [Iso2ServerApplication](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/server/Iso2ServerApplication.html) | `es.uclm.iso2.server` | arranque Spring Boot |
| [Iso2ClientApplication](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/client/Iso2ClientApplication.html) | `es.uclm.iso2.client` | arranque JavaFX |

## Puertas de CFG-00

- Técnicas: CI compilando el reactor completo (padre + 13 módulos) de forma repetible, con los
  14 tests de humo/contrato en verde.
- Humanas: no aplican (no hay CDU).

## Testing

Datos reales de `mvn -B -ntp verify` ejecutado sobre el tag `cfg-iter00` (BUILD SUCCESS, ~40 s):

- **14 tests**, todos estructurales/contractuales:
  - `ContratoBaselineTest` ×10 (uno por módulo de negocio: el módulo compila y arranca contra su
    fachada de `iso2-common`, y el paquete raíz existe),
  - `ArquitecturaCommonTest` ×2 (ArchUnit: estructura de paquetes y dependencias de los contratos),
  - `Iso2ServerApplicationTests` ×1 (contexto Spring Boot del server-app) y
    `ClienteCaparazonTest` ×1 (capa no-UI del client-app).
- **JaCoCo:** medido pero **sin puerta** (umbral 0,00): server-app 2/4 líneas (50 %),
  client-app 0/12 e `iso2-common` 0/21. Cada CDU activa su propia puerta desde Iter1 (D24).
- **CI** `construir` en verde en el PR #7: compilar + testear + generar Javadoc de todos los módulos.
- **Testeo humano:** no aplica (no hay CDU; la puerta pasa a TC humanos del CDU en D28).

[← Wiki](Home)

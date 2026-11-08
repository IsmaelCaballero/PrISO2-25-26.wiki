# Iter0 · CFG-00 — esqueleto Maven multi-módulo

**CDU:** ninguno (preparación de ingeniería de software) · **Configuración:** CFG-00 ·
**Rama:** `feature/iter00-esqueleto` · **PR:** [#6](https://github.com/IsmaelCaballero/PrISO2-25-26/pull/6)
(fusionado) · **Tag:** `cfg-iter00` · **Issue:** #7 (cerrada) · **Fecha:** 07/11/2026

No aporta funciones de paciente: deja el tronco preparado para que las 20 iteraciones siguientes
puedan crecer sin reescribir la arquitectura. Es la base sobre la que todas las versiones
siguientes son **aditivas** (regla D01).

## Componentes creados

| Componente | Versión inicial | Contenido |
|---|---|---|
| POM padre `es.uclm.iso2:iso2-parent` | 1.0.0 | reactor Maven de 14 módulos, Java 17, Spring Boot 3.2.11, JavaFX 17.0.10, JUnit 5.10.2, AssertJ, Mockito, ArchUnit, H2, Flyway, JavaDoc, JaCoCo, GitHub Actions |
| `iso2-common` | **1.0.0** | contratos entre módulos: fachadas `CatalogoFacade`, `AgendaFacade`, `SolicitudFacade`, `CitasFacade`, `ResultadosFacade` + `ResultadoDTO` + excepciones de dominio + `HealthController` |
| `iso2-dominio` | 1.0.0 | modelo de dominio inicial: `Rol`, `Prueba` (código único, descripción, duración, radiación), `Agenda`/`Franja`/`Festivo` (sin solapes), `Solicitud`, `Cita`, `Resultado` |
| `iso2-catalogo`, `iso2-agendas`, `iso2-solicitudes`, `iso2-citas`, `iso2-resultados`, `iso2-auditoria`, `iso2-integracion`, `iso2-notificaciones`, `iso2-informes`, `iso2-estadisticas` | **1.0.0** | módulos de negocio con su paquete y `package-info.java` describiendo el CDU que albergan y el plan de incrementos (los datos de ejemplo de cada CDU se van añadiendo en su iteración) |
| `iso2-client-app` | **0.1.0-SNAPSHOT** | app JavaFX vacía (ventana de arranque): interfaz de usuario |
| `iso2-server-app` | **0.1.0-SNAPSHOT** | app Spring Boot vacía: API REST + H2 + Flyway (`V1.0.0__baseline.sql`) |

## Infraestructura de configuración dejada en esta iteración

- Ramas `main` / `develop` con flujo GitLab simplificado y merges `--no-ff` (D13).
- CI GitHub Actions `construir`: `mvn -B verify javadoc:javadoc` en `pull_request` hacia `main`/`develop` y en `push` a esas ramas.
- Versionado semántico con regla de compatibilidad de contratos (D01) y trazabilidad commit→PR→issue→CDU/RF→CFG→tag (D02).
- Cesión de la puerta de casos de prueba al alumno (D24) y luego a TC humanos del CDU (D28).

## Diagramas

No hay: en CFG-00 todavía no hay CDU implementado que modelar. La primera documentación de
modelado (PlantUML) corresponde a la Iter1/CDU16 y está en
[`docs/modelo/iter01`](https://github.com/IsmaelCaballero/PrISO2-25-26/tree/develop/docs/modelo/iter01).

## Puertas de CFG-00

- Técnicas: CI compilando los 14 módulos de forma repetible.
- Humanas: no aplican (no hay CDU).

[← Wiki](Home)

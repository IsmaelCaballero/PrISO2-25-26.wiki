# Iter3 · CFG-03 — CDU13: Gestionar agendas de médicos y técnicos

**CDU:** CDU13 (RF13) · **Configuración:** CFG-03 · **Rama:** `feature/iter03-cdu13-agendas` (dos
sesiones: parte servidora + cliente/integración, división autorizada en CONTEXT.md §7) ·
**PR:** [#18](https://github.com/IsmaelCaballero/PrISO2-25-26/pull/18) (fusionado, merge `b072b34`) ·
**Tag:** `cfg-iter03` · **Issue:** #15 (cerrada) · **Fecha:** 08/11/2026

Agendas por profesional con franjas de disponibilidad sin solapes (los bordes que se tocan no
solapan), festivos que mandan sobre las franjas en ambos sentidos, una agenda por profesional,
RBAC ampliado con `agenda:leer`/`agenda:escribir` y auditoría SHA-256 encadenada.

## Componentes que cambian

| Componente | Versión | Trabajo realizado |
|---|---|---|
| `iso2-common` | 1.1.0 | `AgendaFacade` extendida en minor sin tocar el baseline: `listarAgendas`/`buscarPorProfesional`/`crearAgenda`/franjas/festivos + records `AgendaDTO`/`FranjaGestionDTO`/`FestivoDTO` + excepciones `AgendaNoEncontradoException`/`AgendaConflictoException` (SOLAPE/FESTIVO/AGENDA_DUPLICADA) |
| `iso2-agendas` | 1.0.0 → **1.1.0** | dominio JPA `Agenda`/`Franja`/`Festivo` + auditoría encadenada con GENESIS; reglas de invariantes en el POJO; REST `/api/agendas` (404/409/400). Fix: Hibernate no reasigna ids de hijos en cascada → repositorios específicos de franja/festivo — 15/15 servicio + ArchUnit 4/4, JaCoCo ≥ 60 % |
| `iso2-seguridad` | 1.1.0 | matriz RBAC ampliada: ADMIN todo; MEDICO/TECNICO/RECEPCIONISTA leen; RECEPCIONISTA también escribe; CELADOR fuera |
| `iso2-server-app` | 0.1.2 → **0.1.3** | montaje de `iso2-agendas`, cadena de seguridad, Flyway `V1.3.0__cdu13_agendas.sql` (4 tablas + semilla dev) — `AgendasApiTest` 16/16 + `AgendasClienteServidorIntegracionTest` 7/7 (servidor real en RANDOM_PORT) |
| `iso2-client-app` | 0.1.2 → **0.1.3** | `ApiClienteAgendas`, secciones Catálogo/Agendas, `VistaGestionAgendas` (edición ADMIN/RECEPCIONISTA) y `VistaConsultaAgendas` (lectura MEDICO/TECNICO) — 37/37 tests, 11 contra HTTP real |

## Diagramas (PlantUML, D31)

Fuentes en [`docs/modelo/iter03`](https://github.com/IsmaelCaballero/PrISO2-25-26/tree/develop/docs/modelo/iter03) (`.puml` + `.png` versionados; bajo cada diagrama hay un enlace al PNG a tamaño completo).

**Casos de uso** — consulta de agenda y huecos libres (UC13.1-2), alta/baja de franjas y festivos
(UC13.3-7), `<<include>>` de solape y festivo (UC13.8-9) y de la auditoría (UC13.10), todo
`<<include>>` en la autenticación/autorización CDU17.

<img src="https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter03-cdu13-casos-uso.png" alt="CDU13 casos de uso" width="680"/>

[Ver a tamaño completo](https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter03-cdu13-casos-uso.png)

**Secuencia** — `GET /api/agendas/{pid}/libres` (200), alta de franja con ramas 404/409 SOLAPE/409
FESTIVO/400, alta de festivo con "el festivo manda" (409 en ambos sentidos) y el 403 de la matriz
sin llegar al servicio.

<img src="https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter03-cdu13-secuencia.png" alt="CDU13 secuencia" width="760"/>

[Ver a tamaño completo](https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter03-cdu13-secuencia.png)

**Clases de análisis** — agenda de profesional, franja, festivo, hueco libre, conflicto
(SOLAPE/FESTIVO/AGENDA_DUPLICADA), auditoría y permiso de agenda; invariantes del CDU.

<img src="https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter03-cdu13-clases-analisis.png" alt="CDU13 clases de analisis" width="640"/>

[Ver a tamaño completo](https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter03-cdu13-clases-analisis.png)

**Clases de diseño** — contrato `AgendaFacade` 1.1.0, `iso2-agendas` 1.1.0 (dominio/repositorio/
servicio/web), RBAC ampliado en `iso2-seguridad`, `ConfigSeguridad` 0.1.3 y la parte de cliente.

<img src="https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter03-cdu13-clases-diseno.png" alt="CDU13 clases de diseno" width="900"/>

[Ver a tamaño completo](https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter03-cdu13-clases-diseno.png)

## Clases creadas (Javadoc)

Enlaces a la ficha Javadoc de la **última compilación de `develop`** (regla D32); el estado exacto
de CFG-03 es el del tag `cfg-iter03`.

| Clase | Rol |
|---|---|
| [AgendaFacade](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/agendas/AgendaFacade.html) | contrato CDU13 ampliado a 1.1.0 con los records anidados `AgendaDTO`, `FranjaDTO`, `FranjaGestionDTO` y `FestivoDTO` |
| [AgendaNoEncontradoException](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/agendas/AgendaNoEncontradoException.html) · [AgendaConflictoException](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/agendas/AgendaConflictoException.html) | errores de contrato (→ 404 / 409 con `Conflicto` SOLAPE·FESTIVO·AGENDA_DUPLICADA) |
| [Agenda](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/agendas/dominio/Agenda.html) | entidad JPA, una por profesional; invariantes y huecos libres en el POJO |
| [Franja](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/agendas/dominio/Franja.html) · [Festivo](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/agendas/dominio/Festivo.html) | disponibilidad y no disponibilidad; el festivo manda en ambos sentidos |
| [AuditoriaAgendas](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/agendas/dominio/AuditoriaAgendas.html) | auditoría SHA-256 encadenada con GENESIS |
| [AgendaRepositorio](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/agendas/repositorio/AgendaRepositorio.html) · [FranjaRepositorio](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/agendas/repositorio/FranjaRepositorio.html) · [FestivoRepositorio](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/agendas/repositorio/FestivoRepositorio.html) · [AuditoriaAgendasRepositorio](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/agendas/repositorio/AuditoriaAgendasRepositorio.html) | acceso a datos; repositorios específicos de franja/festivo tras el fix de ids en cascada |
| [AgendaServicio](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/agendas/servicio/AgendaServicio.html) | casos de uso: agendas, franjas, festivos, huecos libres, auditoría |
| [AgendaControlador](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/agendas/web/AgendaControlador.html) | REST `/api/agendas` (consulta, `/libres`, alta/baja de franjas y festivos) |
| [AgendaManejadorErrores](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/agendas/web/AgendaManejadorErrores.html) | advice → 400/404/409 con `ApiError` |
| [ApiClienteAgendas](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/client/api/ApiClienteAgendas.html) | capa no-UI del cliente para agendas |
| [VistaGestionAgendas](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/client/ui/VistaGestionAgendas.html) · [VistaConsultaAgendas](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/client/ui/VistaConsultaAgendas.html) | edición (ADMIN/RECEPCIONISTA) y lectura (MEDICO/TECNICO) |

## Puertas de CFG-03

- Técnicas (verdes): solapes/festivos probados por HTTP en ambos sentidos, test de franjas libres
  con la semilla (festivo excluido), ArchUnit de frontera (citas no depende de tablas de agendas),
  JaCoCo ≥ 60 %, ambas apps 0.1.3, CI 14/14.
- Humanas: **TC de CDU13** (D28) — plantilla en [`docs/tc/cdu13-tc-humanos.md`](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/docs/tc/cdu13-tc-humanos.md), pendiente de Ismael.

## Testing

Medición real con `mvn -B -ntp verify` ejecutado sobre el tag `cfg-iter03` (BUILD SUCCESS):

- **172 tests en total** (109 heredados + **63 nuevos** de esta CFG):
  - `iso2-agendas` **20**: `AgendaServicioTest` ×15 (solapes —los bordes que se tocan no solapan—,
    festivo que manda en ambos sentidos, una agenda por profesional, huecos libres con festivo
    excluido, auditoría encadenada verificable) y `ArquitecturaAgendasTest` ×4 (ArchUnit de
    frontera: `iso2-citas` no puede tocar las tablas de agendas).
  - `iso2-server-app` **46**: `AgendasApiTest` ×16 (HTTP real: 404, 409 SOLAPE/FESTIVO/
    AGENDA_DUPLICADA, 400, y 403 de la matriz sin llegar al servicio) y
    `AgendasClienteServidorIntegracionTest` ×7 (**servidor real en `RANDOM_PORT`**: flujo
    cliente↔servidor completo con Bearer). Siguen `SeguridadApiTest` ×17 y
    `CatalogoApiSmokeTest` ×5 en verde.
  - `iso2-client-app` **37**: `ApiClienteAgendasTest` ×11 (contra HTTP real, sin mocks),
    `NavegacionPorRolTest` ×16 (10 nuevos con los flujos MEDICO/TECNICO/RECEPCIONISTA/CELADOR),
    `ApiClienteCatalogoTest` ×5, `ApiClienteAutenticacionTest` ×4 y `ClienteCaparazonTest` ×1.
- **JaCoCo**: `iso2-agendas` 81,8 % líneas / 67,5 % ramas con puerta nueva **≥ 60 %**;
  `iso2-client-app` sube a 92,5 % / 85 % ramas; `iso2-server-app` 93,8 %. Regresiones: ninguna —
  catálogo 96,5 % y seguridad 95,9 % se mantienen sobre sus puertas (60 % y 85 %).
- **CI** en verde en el PR #18 (14/14 módulos) tras las dos sesiones de la iteración.
- **Testeo humano:** ver puerta D28 en «Puertas de CFG-03» (plantilla de TC de CDU13 pendiente).

[← Wiki](Home)

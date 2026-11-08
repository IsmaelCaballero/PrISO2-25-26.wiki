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

## Puertas de CFG-03

- Técnicas (verdes): solapes/festivos probados por HTTP en ambos sentidos, test de franjas libres
  con la semilla (festivo excluido), ArchUnit de frontera (citas no depende de tablas de agendas),
  JaCoCo ≥ 60 %, ambas apps 0.1.3, CI 14/14.
- Humanas: **TC de CDU13** (D28) — plantilla en [`docs/tc/cdu13-tc-humanos.md`](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/docs/tc/cdu13-tc-humanos.md), pendiente de Ismael.

[← Wiki](Home)

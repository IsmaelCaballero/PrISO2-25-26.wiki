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
| `iso2-common` | 1.0.0 → **1.1.0** | `CatalogoFacade` con DTOs record y `Paginacion`/`ApiError`; contratos congelados por minor |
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

## Puertas de CFG-01

- Técnicas (verdes): CI `mvn -B verify javadoc:javadoc`, JaCoCo del módulo, smoke HTTP en server-app.
- Humanas: **TC de CDU16** (D28) — plantilla en [`docs/tc/cdu16-tc-humanos.md`](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/docs/tc/cdu16-tc-humanos.md), pendiente de que Ismael la rellene y ejecute.

[← Wiki](Home)

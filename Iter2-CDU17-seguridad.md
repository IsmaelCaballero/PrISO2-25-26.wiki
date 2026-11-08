# Iter2 · CFG-02 — CDU17: Gestionar seguridad y permisos

**CDU:** CDU17 (RF17) · **Configuración:** CFG-02 · **Rama:** `feature/iter02-cdu17-seguridad` ·
**PR:** [#14](https://github.com/IsmaelCaballero/PrISO2-25-26/pull/14) (fusionado, merge `870524e`) ·
**Tag:** `cfg-iter02` · **Issue:** #13 (cerrada) · **Fecha:** 08/11/2026

Autenticación con cuentas locales (BCrypt), bloqueo temporal por intentos, sesiones JWT stateless
firmadas con secreto del entorno, y matriz rol→permiso aplicada como filtro en **todos** los
endpoints (deny-by-default).

## Componentes que cambian

| Componente | Versión | Trabajo realizado |
|---|---|---|
| `iso2-common` | 1.1.0 | `AutenticacionFacade` ya definida en el baseline; se implementa en esta iteración |
| `iso2-seguridad` | 1.0.0 → **1.1.0** | dominio `Usuario` JPA (BCrypt + bloqueo 5 intentos/15 min), `Rol`, `Permiso` + `MatrizPermisos` autoritativa; `SeguridadServicio` (con `@Transactional(noRollbackFor=…)` para que el bloqueo persista); `JwtUtils` HS256 con secreto solo por `ISO2_JWT_SECRET` (fail-fast); `POST /api/auth/login` + `JwtAutenticacionFiltro` — 36/36 tests, JwtUtils 100 % línea |
| `iso2-server-app` | 0.1.1 → **0.1.2** | cadena stateless + matriz RBAC por endpoint (GET catálogo cualquier rol, escritura solo ADMIN, h2-console solo ADMIN), 401/403 con `ApiError`; Flyway `V1.2.0__cdu17_seguridad.sql` con 6 cuentas semilla — 23/23 tests (matriz RBAC completa + ciclo de bloqueo real) |
| `iso2-client-app` | 0.1.1 → **0.1.2** | `ApiClienteAutenticacion` + `VistaInicioSesion` login-first, catálogo con Bearer, `NavegacionPorRol` (menú editable solo ADMIN) + `VistaConsultaCatalogo` — 16/16 tests |

## Diagramas (PlantUML, D31)

Fuentes en [`docs/modelo/iter02`](https://github.com/IsmaelCaballero/PrISO2-25-26/tree/develop/docs/modelo/iter02) (`.puml` + `.png` versionados; bajo cada diagrama hay un enlace al PNG a tamaño completo).

**Casos de uso** — login (UC17.1) con `<<include>>` de verificación BCrypt y emisión JWT,
`<<extend>>` de bloqueo por intentos, y autenticación/autorización silenciosa del filtro
(UC17.5-6) encadenada a los UC16 del catálogo.

<img src="https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter02-cdu17-casos-uso.png" alt="CDU17 casos de uso" width="620"/>

[Ver a tamaño completo](https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter02-cdu17-casos-uso.png)

**Secuencia** — inicio de sesión (flujo principal + credenciales inválidas + 5º intento con
bloqueo) y petición con Bearer a través de `JwtAutenticacionFiltro` (200 / 401 / 403 con `ApiError`).

<img src="https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter02-cdu17-secuencia.png" alt="CDU17 secuencia" width="700"/>

[Ver a tamaño completo](https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter02-cdu17-secuencia.png)

**Clases de análisis** — cuenta con bloqueo temporal, rol, permiso, matriz de permisos, sesión,
operación protegida.

<img src="https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter02-cdu17-clases-analisis.png" alt="CDU17 clases de analisis" width="620"/>

[Ver a tamaño completo](https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter02-cdu17-clases-analisis.png)

**Clases de diseño** — `iso2-seguridad` 1.1.0 (dominio/repositorio/servicio/web), `ConfigSeguridad`
del server-app y capa API+UI del client-app 0.1.2.

<img src="https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter02-cdu17-clases-diseno.png" alt="CDU17 clases de diseno" width="900"/>

[Ver a tamaño completo](https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/images/iter02-cdu17-clases-diseno.png)

## Puertas de CFG-02

- Técnicas (verdes): CI 14/14 módulos, matriz RBAC parametrizada en server-app, ciclo de bloqueo
  real sobre H2, JaCoCo del módulo.
- Humanas: **TC de CDU17** (D28) — plantilla en [`docs/tc/cdu17-tc-humanos.md`](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/docs/tc/cdu17-tc-humanos.md) (incluye TC de token caducado y de recorrido de la matriz), pendiente de Ismael.

[← Wiki](Home)

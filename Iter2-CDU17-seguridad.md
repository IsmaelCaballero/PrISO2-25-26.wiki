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

## Clases creadas (Javadoc)

Enlaces a la ficha Javadoc de la **última compilación de `develop`** (regla D32); el estado exacto
de CFG-02 es el del tag `cfg-iter02`.

| Clase | Rol |
|---|---|
| [Usuario](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/seguridad/dominio/Usuario.html) | entidad JPA: BCrypt, bloqueo a los 5 intentos durante 15 min, invariantes en el POJO |
| [Rol](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/seguridad/dominio/Rol.html) · [Permiso](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/seguridad/dominio/Permiso.html) | enums del RBAC (6 roles, permisos `catalogo:*`…) |
| [MatrizPermisos](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/seguridad/dominio/MatrizPermisos.html) | matriz autoritativa rol→permiso (deny-by-default) |
| [CredencialesInvalidasException](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/seguridad/dominio/CredencialesInvalidasException.html) · [CuentaBloqueadaException](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/seguridad/dominio/CuentaBloqueadaException.html) | fallos de login (→ 401 / 423) |
| [UsuarioRepositorio](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/seguridad/repositorio/UsuarioRepositorio.html) | Spring Data JPA sobre `usuarios` |
| [SeguridadServicio](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/seguridad/servicio/SeguridadServicio.html) | login con bloqueo temporal persistente (`noRollbackFor`) |
| [JwtUtils](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/seguridad/servicio/JwtUtils.html) | HS256 con secreto solo por `ISO2_JWT_SECRET` (fail-fast) |
| [ControladorAutenticacion](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/seguridad/web/ControladorAutenticacion.html) | `POST /api/auth/login` (200 + JWT / 401 / 423) |
| [JwtAutenticacionFiltro](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/seguridad/web/JwtAutenticacionFiltro.html) | filtro stateless que valida el Bearer y aplica la matriz a todos los endpoints |
| [ConfigSeguridad](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/server/ConfigSeguridad.html) | cadena stateless del server-app + RBAC por endpoint (sustituye al Basic de Iter1) |
| [ApiClienteAutenticacion](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/client/api/ApiClienteAutenticacion.html) | login del cliente y gestión del Bearer |
| [NavegacionPorRol](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/client/NavegacionPorRol.html) | menú y vistas accesibles según el rol del JWT |
| [VistaInicioSesion](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/client/ui/VistaInicioSesion.html) · [VistaConsultaCatalogo](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/client/ui/VistaConsultaCatalogo.html) | login-first y catálogo de solo lectura para roles no-ADMIN |

## Puertas de CFG-02

- Técnicas (verdes): CI 14/14 módulos, matriz RBAC parametrizada en server-app, ciclo de bloqueo
  real sobre H2, JaCoCo del módulo.
- Humanas: **TC de CDU17** (D28) — plantilla en [`docs/tc/cdu17-tc-humanos.md`](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/docs/tc/cdu17-tc-humanos.md) (incluye TC de token caducado y de recorrido de la matriz), pendiente de Ismael.

## Testing

Medición real con `mvn -B -ntp verify` ejecutado sobre el tag `cfg-iter02` (BUILD SUCCESS):

- **109 tests en total** (47 heredados + **62 nuevos** de esta CFG):
  - `iso2-seguridad` **36**: `MatrizPermisosTest` ×7 (cada rol × permiso, deny-by-default),
    `JwtUtilsTest` ×7 (firmar/validar/caducado, fallo de arranque sin `ISO2_JWT_SECRET`),
    `SeguridadServicioTest` ×6 (5 intentos → bloqueo, desbloqueo a los 15 min, el bloqueo
    persiste pese al `@Transactional` con `noRollbackFor`), `UsuarioTest` ×3 (BCrypt y
    invariantes), `ControladorAutenticacionTest` ×5 (MockMvc 200/401/423),
    `JwtAutenticacionFiltroTest` ×3 y `ArquitecturaSeguridadTest` ×4.
  - `iso2-server-app` **23**: `SeguridadApiTest` ×17 — matriz RBAC recorrida endpoint a endpoint
    sobre HTTP real + H2 + Flyway (cada rol contra GET/POST del catálogo y `h2-console`), y
    **ciclo de bloqueo real** (5 logins fallidos → 423, y 200 al expirar el bloqueo).
  - `iso2-client-app` **16**: `ApiClienteAutenticacionTest` ×4, `NavegacionPorRolTest` ×6 (menú
    por rol), `ApiClienteCatalogoTest` ×5 (ahora con Bearer) y `ClienteCaparazonTest` ×1.
- **JaCoCo**: `iso2-seguridad` 95,8 % líneas / 90,9 % ramas con puerta nueva **≥ 85 %** (primera
  puerta alta, por tratarse de código de seguridad); `iso2-client-app` sube a 86,1 % (75 % ramas);
  `iso2-server-app` 93,3 %. Las puertas de Iter1 siguen activas y en verde
  (catálogo 96,5 %, server 91,7 % sobre su propio código).
- **CI** en verde en el PR #14; el secreto JWT solo viaja por `ISO2_JWT_SECRET` y `JwtUtilsTest`
  prueba el fallo de arranque cuando falta (fail-fast).
- **Testeo humano:** ver puerta D28 en «Puertas de CFG-02» (plantilla de TC de CDU17 pendiente).

[← Wiki](Home)

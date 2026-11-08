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
| `iso2-common` | 1.0.0 → **1.1.0** | `PruebaCatalogoFacade` ampliada con DTOs record y excepciones `CatalogoNoEncontradoException`/`CatalogoConflictoException`; se apoyan en `Paginacion`/`ApiError` del baseline; contratos congelados por minor |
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

## Clases creadas (Javadoc)

Cada nombre enlaza a su ficha de Javadoc de la **última compilación de `develop`** (regla D32); el
estado exacto de CFG-01 es el del tag `cfg-iter01`.

| Clase | Rol |
|---|---|
| [PruebaCatalogoFacade](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/catalogo/PruebaCatalogoFacade.html) | contrato CDU16 ampliado a 1.1.0, con los records anidados `PruebaImagenDTO`, `ProtocoloDTO` y `PoliticaDTO` |
| [CatalogoNoEncontradoException](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/catalogo/CatalogoNoEncontradoException.html) · [CatalogoConflictoException](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/common/catalogo/CatalogoConflictoException.html) | excepciones de dominio del contrato (→ 404 / 409) |
| [TipoPrueba](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/catalogo/dominio/TipoPrueba.html) | entidad JPA con `codigo` único, baja lógica y métodos de invariantes |
| [Protocolo](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/catalogo/dominio/Protocolo.html) · [Politica](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/catalogo/dominio/Politica.html) | embebidos de preparación y política administrativa |
| [AuditoriaCatalogo](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/catalogo/dominio/AuditoriaCatalogo.html) | registro de auditoría con `hashAnterior`/`hash` SHA-256 encadenado y `auditoriaVerificable()` |
| [TipoPruebaRepositorio](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/catalogo/repositorio/TipoPruebaRepositorio.html) · [AuditoriaCatalogoRepositorio](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/catalogo/repositorio/AuditoriaCatalogoRepositorio.html) | acceso a datos Spring Data JPA |
| [CatalogoServicio](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/catalogo/servicio/CatalogoServicio.html) | caso de uso: alta/edición/baja lógica/reactivación + auditoría |
| [CatalogoControlador](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/catalogo/web/CatalogoControlador.html) | REST `/api/catalogo/pruebas` (201/200/204 + `/reactivar`) |
| [CatalogoManejadorErrores](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/catalogo/web/CatalogoManejadorErrores.html) | `@RestControllerAdvice` → 400/404/409 con `ApiError` |
| [ConfigSeguridad](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/server/ConfigSeguridad.html) | RBAC transitorio Basic BCrypt del server-app (se sustituye en Iter2) |
| [ApiClienteCatalogo](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/client/api/ApiClienteCatalogo.html) · [ApiException](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/client/api/ApiException.html) | capa no-UI del cliente: llamadas HTTP al catálogo |
| [VistaAdminCatalogo](https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/es/uclm/iso2/client/ui/VistaAdminCatalogo.html) | pantalla JavaFX de administración del catálogo |

## Puertas de CFG-01

- Técnicas (verdes): CI `mvn -B verify javadoc:javadoc`, JaCoCo del módulo, smoke HTTP en server-app.
- Humanas: **TC de CDU16** (D28) — plantilla en [`docs/tc/cdu16-tc-humanos.md`](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/develop/docs/tc/cdu16-tc-humanos.md), pendiente de que Ismael la rellene y ejecute.

## Testing

Medición real con `mvn -B -ntp verify` ejecutado sobre el tag `cfg-iter01` (BUILD SUCCESS):

- **47 tests en total** (14 heredados de CFG-00 + **33 nuevos** de esta CFG):
  - `iso2-catalogo` **24**: `CatalogoServicioTest` ×10 (unicidad de código, baja lógica idempotente
    que no borra una prueba en uso, reactivación, cadena SHA-256 verificable),
    `CatalogoControladorTest` ×9 (MockMvc: 201/200/204 y 400/404/409 con `ApiError`),
    `ArquitecturaCatalogoTest` ×4 (ArchUnit: capas dominio→servicio→web sin saltos) y
    `ContratoBaselineTest` ×1.
  - `iso2-server-app` **6**: `CatalogoApiSmokeTest` ×5 (HTTP real + H2 + Flyway: 401 sin credencial,
    403 rol sin permiso, 200/201/400) y `Iso2ServerApplicationTests` ×1.
  - `iso2-client-app` **6**: `ApiClienteCatalogoTest` ×5 (contra servidor HTTP real, no mocks) y
    `ClienteCaparazonTest` ×1.
- **JaCoCo** (umbral por módulo, D24): `iso2-catalogo` 96,5 % líneas / 75 % ramas,
  `iso2-client-app` 79,2 % / 75 %, `iso2-server-app` 91,7 %; puerta subida a **≥ 60 %** en los tres
  módulos activos (el resto sigue en 0,00 hasta activar su CDU).
- **CI** `construir` en verde en el PR #10 (compilar + testear + Javadoc de los 14 módulos).
- **Testeo humano:** ver puerta D28 en «Puertas de CFG-01» (plantilla de TC de CDU16 pendiente).

[← Wiki](Home)

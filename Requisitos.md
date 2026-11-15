# Requisitos del proyecto (RF01–RF20)

Listado completo de los **20 requisitos funcionales** del enunciado del proyecto
(Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica del SESCAM), en formato
texto descargable. El enunciado establece el mapeo **1 requisito funcional = 1 caso de uso
(CDU)** y **1 CDU = 1 iteración** del proceso PUD (supuestos S1 y S2 de la planificación).

> Fuente: catálogo de la §2 de `docs/planificacion-PUD.md` en el repositorio, con el alcance
> de implementación de cada CDU tomado de `PLAN.md` §4 (desglose servidor/cliente).

**Actores del sistema:** Paciente, Médico, Administrativo, Administrador del sistema.
Todos los usuarios autenticados tienen **un único rol** (supuesto de simplificación D10).

---

## 1. Requisitos del actor PACIENTE

### RF01 — Consultar y gestionar mis citas (CDU01)
El paciente consulta desde su portal las citas que tiene asignadas y gestiona por sí mismo
sus confirmaciones, cambios de fecha/hora y cancelaciones, siempre sobre citas propias y en
estados válidos.
- **Prioridad negocio:** Alta · **Riesgo/Complejidad:** Media
- **Realización:** iteración 9 (`iso2-citas` 1.3.0 self-service; vista cliente «Mis citas»).

### RF02 — Recibir notificaciones y recordatorios (CDU02)
El paciente recibe avisos y recordatorios del sistema: recordatorios de cita, indicaciones
de preparación de la prueba y disponibilidad de informes, sin que un fallo del canal de
mensajería bloquee la operación de negocio.
- **Prioridad negocio:** Alta · **Riesgo/Complejidad:** Media (infraestructura de mensajería)
- **Realización:** iteración 10 (`iso2-comunicacion` 1.1.0; campana en cliente + email simulado).

### RF03 — Gestionar historial de pruebas realizadas (CDU03)
El paciente consulta su historial de pruebas ya realizadas (fechas, resultados disponibles),
de forma completa y trazable.
- **Prioridad negocio:** Media · **Riesgo/Complejidad:** Media
- **Realización:** iteración 13 (`iso2-pacientes` 1.2.0; vista cliente Historial).

### RF04 — Comunicar incidencias y responder encuestas (CDU04)
El paciente puede comunicar incidencias sobre el servicio y responder a las encuestas de
satisfacción que el sistema le remite.
- **Prioridad negocio:** Baja · **Riesgo/Complejidad:** Baja
- **Realización:** iteración 18 (`iso2-comunicacion` 1.2.0; alta de incidencia + encuesta en cliente).

### RF05 — Consultar pruebas de seguimiento y revisiones periódicas (CDU05)
El paciente consulta las pruebas de seguimiento y revisiones periódicas que le corresponden
y su programación futura (próximas revisiones).
- **Prioridad negocio:** Media · **Riesgo/Complejidad:** Media
- **Realización:** iteración 14 (`iso2-solicitudes` 1.4.0; vista cliente Próximas revisiones).

---

## 2. Requisitos del actor MÉDICO

### RF06 — Solicitar/prescribir pruebas con indicación clínica y prioridad (CDU06)
El médico prescribe pruebas diagnósticas indicando la prueba del catálogo, la indicación
clínica y la prioridad de la solicitud. Es el núcleo del dominio.
- **Prioridad negocio:** **Crítica** · **Riesgo/Complejidad:** **Alta** (núcleo del dominio)
- **Realización:** iteración 4 (`iso2-solicitudes` 1.1.0; pantallas Nueva solicitud + listado).

### RF07 — Prescribir pruebas de seguimiento con periodicidad (CDU07)
El médico prescribe pruebas de seguimiento periódico con una periodicidad definida; el motor
de recurrencias genera automáticamente las nuevas necesidades (y sus citas) al cumplirse.
- **Prioridad negocio:** Alta · **Riesgo/Complejidad:** Alta (motor de recurrencias)
- **Realización:** iteración 11 (`iso2-solicitudes` 1.2.0; prescripción de seguimiento).

### RF08 — Consultar estado de solicitudes y agendas disponibles (CDU08)
El médico consulta en todo momento el estado de sus solicitudes (tracking) y las agendas y
huecos disponibles para sus pacientes.
- **Prioridad negocio:** Alta · **Riesgo/Complejidad:** Media
- **Realización:** iteración 12 (`iso2-solicitudes` 1.3.0 + `iso2-agendas` 1.2.0; tracking + huecos).

### RF09 — Consultar informes e imágenes (CDU09)
El médico consulta los informes radiológicos y las imágenes asociadas, con visor de imágenes
DICOM integrado.
- **Prioridad negocio:** Alta · **Riesgo/Complejidad:** **Alta** (PACS/DICOM)
- **Realización:** iteración 16 (`iso2-informes` 1.1.0 + `iso2-integracion` 1.3.0 DICOM store; visor en cliente).

### RF10 — Consultar estadísticas de sus solicitudes (CDU10)
El médico consulta estadísticas básicas de su actividad: volúmenes de solicitudes, tiempos
de espera de sus pacientes, tasas de realización.
- **Prioridad negocio:** Baja · **Riesgo/Complejidad:** Baja
- **Realización:** iteración 17 (`iso2-reporting` 1.1.0; dashboard de esperas).

---

## 3. Requisitos del actor ADMINISTRATIVO

### RF11 — Alta/modificación/baja de pacientes (CDU11)
El administrativo gestiona el alta, la modificación y la baja de pacientes, integrando el
alta con el sistema de Admisión externo.
- **Prioridad negocio:** Alta · **Riesgo/Complejidad:** Media (integra con Admisión)
- **Realización:** iteración 8 (`iso2-pacientes` 1.1.0 + `iso2-integracion` 1.2.0; pantalla alta/modif/baja).

### RF12 — Gestionar citas: asignar, reprogramar, cancelar (CDU12)
El administrativo asigna citas a los huecos de agenda, las reprograma y las cancela, con
motor de asignación de huecos ↔ solicitudes. Toda acción queda atribuida y auditada.
- **Prioridad negocio:** **Crítica** · **Riesgo/Complejidad:** **Alta** (motor de asignación de huecos)
- **Realización:** iteración 5 (`iso2-citas` 1.1.0; gestión de citas en cliente).

### RF13 — Gestionar agendas de médicos y técnicos (CDU13)
El administrativo crea y gestiona las agendas de médicos, técnicos y salas, definiendo sus
huecos disponibles. Es la base sobre la que se asignan todas las citas.
- **Prioridad negocio:** **Crítica** · **Riesgo/Complejidad:** **Alta** (base de asignación de citas)
- **Realización:** iteración 3 (`iso2-agendas` 1.1.0; pantallas agenda día/semana).

### RF14 — Gestionar listas de espera, prioridades y huecos (CDU14)
El administrativo gestiona las listas de espera con sus prioridades, y reubica pacientes
cuando se liberan huecos.
- **Prioridad negocio:** Alta · **Riesgo/Complejidad:** Media
- **Realización:** iteración 7 (`iso2-citas` 1.2.0; pantallas de listas de espera).

### RF15 — Generar informes operativos (CDU15)
El administrativo genera informes operativos de gestión: ocupación de agendas, tiempos de
espera y tasas de cancelación.
- **Prioridad negocio:** Media · **Riesgo/Complejidad:** Baja
- **Realización:** iteración 19 (`iso2-reporting` 1.2.0; informes de ocupación).

---

## 4. Requisitos del actor ADMINISTRADOR DEL SISTEMA

### RF16 — Configurar parámetros: tipos de prueba, protocolos, políticas (CDU16)
El administrador configura los parámetros del sistema: tipos de prueba del catálogo,
protocolos de preparación y políticas del sistema. El catálogo es la columna vertebral del
dominio: códigos únicos y pruebas en uso no
borrables.
- **Prioridad negocio:** **Crítica** · **Riesgo/Complejidad:** Media (catálogo de pruebas)
- **Realización:** iteración 1 (`iso2-catalogo` 1.1.0 CRUD de tipos de prueba, protocolos y políticas).

### RF17 — Gestionar roles y permisos (CDU17)
El administrador gestiona usuarios, roles y permisos (RBAC). El control de acceso rige toda
operación del sistema; el acceso unificado corporativo (SSO) se integra en CDU19.
- **Prioridad negocio:** **Crítica** · **Riesgo/Complejidad:** Media (transversal de seguridad)
- **Realización:** iteración 2 (`iso2-seguridad` 1.1.0: usuarios, roles, BCrypt, sesión JWT; login y menú por rol).

### RF18 — Auditar actividad y accesos a datos clínicos (CDU18)
El administrador audita la actividad del sistema y los accesos a datos clínicos: toda acción
queda registrada con actor, fecha/hora y motivo (trazabilidad LOPDGDD/RGPD).
- **Prioridad negocio:** Alta · **Riesgo/Complejidad:** Media (trazabilidad LOPDGDD/RGPD)
- **Realización:** iteración 15 (`iso2-seguridad` 1.2.0: registro de accesos + visor de auditoría).

### RF19 — Integrar con sistemas externos (CDU19)
El sistema se integra con los sistemas externos del entorno: SSO corporativo, HCE (historia
clínica electrónica), Admisión y RIS/PACS, mediante estándares HL7/FHIR y DICOM, siempre a
través de fachadas de integración con modos degradados.
- **Prioridad negocio:** Alta · **Riesgo/Complejidad:** **Alta** (máximo riesgo técnico del proyecto)
- **Realización:** iteración 6 (`iso2-integracion` 1.1.0: fachada FHIR/SSO + ping RIS/PACS; spike de viabilidad).

### RF20 — Generar estadísticas globales y reportes de uso (CDU20)
El administrador genera estadísticas globales del sistema y reportes de uso para la
dirección facultativa y de sistemas.
- **Prioridad negocio:** Baja · **Riesgo/Complejidad:** Baja
- **Realización:** iteración 20 (`iso2-reporting` 1.3.0; reportes de uso).

---

## 5. Requisitos transversales (no funcionales) del proyecto

Exigencias que afectan a todos los CDU, derivadas del enunciado y de los planes del proyecto
(`CONTEXT.md`, `PLAN.md`, `SOFTWAREQUALITY.md` — modelo ISO/IEC 25010):

- **Dos aplicaciones:** una servidora (Spring Boot, API REST/JSON, persistencia) y una
  cliente (JavaFX) cuya interfaz varía según el rol autenticado. Toda funcionalidad vive
  primero en el servidor.
- **Seguridad y RGPD:** toda persistencia y consulta de datos clínicos pasa por el control
  de acceso de `iso2-seguridad`; los mensajes de notificación no llevan datos clínicos
  (minimización); la actividad queda auditada (no repudio).
- **Arquitectura:** módulos Maven que solo se comunican a través de interfaces de
  `iso2-common` (mínimo acoplamiento / máxima cohesión, SOLID, MVC por módulo); las
  integraciones externas solo mediante fachadas de `iso2-integracion`.
- **Evolución de componentes:** cada CDU evoluciona su módulo con SemVer compatible
  (*patch* arreglos, *minor* nuevas funciones); un CDU posterior no rompe lo ya entregado.
- **Calidad verificable:** cada CDU trae pruebas automáticas (JUnit, Testcontainers con
  MySQL 8 en `mvn verify`) y requisitos de calidad medibles por característica ISO/IEC
  25010 (adecuación funcional, fiabilidad, seguridad, usabilidad…) con sus TC asociados.

---

## 6. Tabla resumen de trazabilidad

| RF | CDU | Actor | Prioridad | Iteración | Componente · versión |
|----|-----|-------|-----------|-----------|----------------------|
| RF01 | CDU01 Citas del paciente (confirmar/cambiar/cancelar) | Paciente | Alta | 9 | `iso2-citas` 1.3.0 |
| RF02 | CDU02 Notificaciones y recordatorios | Paciente | Alta | 10 | `iso2-comunicacion` 1.1.0 |
| RF03 | CDU03 Historial de pruebas del paciente | Paciente | Media | 13 | `iso2-pacientes` 1.2.0 |
| RF04 | CDU04 Incidencias y encuestas | Paciente | Baja | 18 | `iso2-comunicacion` 1.2.0 |
| RF05 | CDU05 Información de seguimiento/revisiones | Paciente | Media | 14 | `iso2-solicitudes` 1.4.0 |
| RF06 | CDU06 Solicitar/prescribir pruebas | Médico | **Crítica** | 4 | `iso2-solicitudes` 1.1.0 |
| RF07 | CDU07 Seguimiento periódico (recurrencias) | Médico | Alta | 11 | `iso2-solicitudes` 1.2.0 |
| RF08 | CDU08 Estado de solicitudes y agendas | Médico | Alta | 12 | `iso2-solicitudes` 1.3.0 + `iso2-agendas` 1.2.0 |
| RF09 | CDU09 Informes e imágenes (visor DICOM) | Médico | Alta | 16 | `iso2-informes` 1.1.0 + `iso2-integracion` 1.3.0 |
| RF10 | CDU10 Estadísticas del médico | Médico | Baja | 17 | `iso2-reporting` 1.1.0 |
| RF11 | CDU11 CRUD de pacientes | Administrativo | Alta | 8 | `iso2-pacientes` 1.1.0 + `iso2-integracion` 1.2.0 |
| RF12 | CDU12 Gestión de citas (asignación) | Administrativo | **Crítica** | 5 | `iso2-citas` 1.1.0 |
| RF13 | CDU13 Gestión de agendas | Administrativo | **Crítica** | 3 | `iso2-agendas` 1.1.0 |
| RF14 | CDU14 Listas de espera y huecos | Administrativo | Alta | 7 | `iso2-citas` 1.2.0 |
| RF15 | CDU15 Informes operativos | Administrativo | Media | 19 | `iso2-reporting` 1.2.0 |
| RF16 | CDU16 Configurar parámetros (catálogo) | Administrador | **Crítica** | 1 | `iso2-catalogo` 1.1.0 |
| RF17 | CDU17 Roles y permisos (RBAC) | Administrador | **Crítica** | 2 | `iso2-seguridad` 1.1.0 |
| RF18 | CDU18 Auditoría de accesos | Administrador | Alta | 15 | `iso2-seguridad` 1.2.0 |
| RF19 | CDU19 Integraciones (SSO, HCE, RIS/PACS) | Administrador | Alta | 6 | `iso2-integracion` 1.1.0 |
| RF20 | CDU20 Estadísticas globales | Administrador | Baja | 20 | `iso2-reporting` 1.3.0 |

> Nota: las iteraciones 7 y 9 invirtieron su orden original (decisión D23) para que el
> componente `iso2-citas` evolucione de mayor a menor riesgo (1.2.0 = CDU14 antes de
> 1.3.0 = CDU01).

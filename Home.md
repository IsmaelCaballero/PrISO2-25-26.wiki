# PrISO2-25-26 — Ingeniería del Software II (UCLM)

Proyecto **PrISO2** (sistema de pedidos de imágenes radiológicas) desarrollado con proceso
PUD + gestión de configuración por iteraciones (21 iteraciones, CFG-00…CFG-21).

## Ficheros vivos del repositorio

- [README](https://github.com/IsmaelCaballero/PrISO2-25-26) · [CONTEXT](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/main/CONTEXT.md) · [PLAN](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/main/PLAN.md) · [STATUS](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/main/STATUS.md) · [DECISIONS (ADRs)](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/main/DECISIONS.md) · [PROMPTS](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/main/PROMPTS.md) · [mapa de configuraciones](https://github.com/IsmaelCaballero/PrISO2-25-26/blob/main/docs/mapa-configuraciones.md) · [**Javadoc** publicado](https://ismaelcaballero.github.io/PrISO2-25-26/)

## Requisitos del proyecto

- [**Requisitos (RF01–RF21)**](Requisitos) — listado completo de los requisitos
  funcionales en texto (Markdown descargable), con actor, prioridad, riesgo y trazabilidad
  a CDU/iteración/componente, más los requisitos transversales no funcionales.
- [📄 **Enunciado original** (PDF, v1.15.3)](https://raw.githubusercontent.com/wiki/IsmaelCaballero/PrISO2-25-26/enunciadoPracticaESPv1.15.3.pdf) — versionado en la wiki, descargable directamente.

## Trabajo por iteración (componentes + diagramas)

Cada página describe qué se construyó en la iteración, módulo a módulo, con los diagramas
PlantUML correspondientes (las fuentes `.puml` y los `.png` se versionan en
`docs/modelo/iterXX/` del repositorio, regla D31), una tabla de **clases con enlace a su ficha
de Javadoc** y una sección **Testing** con las cifras reales medidas sobre el tag `cfg-iterNN`
(tests, cobertura JaCoCo y puertas vigentes).

| Iteración | CDU | Página |
|---|---|---|
| Iter0 (CFG-00) | — esqueleto | [Iter0 · CFG-00: esqueleto Maven multi-módulo](Iter0-CFG-00-esqueleto) |
| Iter1 (CFG-01) | CDU16 catálogo | [Iter1 · CDU16: catálogo de parámetros](Iter1-CDU16-catalogo) |
| Iter2 (CFG-02) | CDU17 seguridad | [Iter2 · CDU17: seguridad y permisos](Iter2-CDU17-seguridad) |
| Iter3 (CFG-03) | CDU13 agendas | [Iter3 · CDU13: agendas de médicos y técnicos](Iter3-CDU13-agendas) |
| Iter4 (CFG-04) | CDU06 solicitudes | [Iter4 · CDU06: solicitudes de prueba](Iter4-CDU06-solicitudes) |
| Iter5 (CFG-05) | CDU12 citas | [Iter5 · CDU12: gestión de citas](Iter5-CDU12-citas) |
| Iter6 (CFG-06) | CDU19 integraciones (spike) | [Iter6 · CDU19: integración con sistemas externos](Iter6-CDU19-integracion) |
| Iter7 (CFG-07) | CDU14 listas de espera | [Iter7 · CDU14: listas de espera](Iter7-CDU14-listas-espera) |

Los diagramas se pueden ver también, con hipervínculo a tamaño completo, en los README de
`docs/modelo/iter01`…`iter07`.

> **Nota sobre los enlaces Javadoc (D32):** apuntan a
> <https://ismaelcaballero.github.io/PrISO2-25-26/apidocs/…>, que refleja **solo la última
> compilación de `develop`** (workflow `javadoc.yml`). El estado exacto de cada CFG se ve
> chequeando su tag `cfg-iterNN` y ejecutando `mvn javadoc:aggregate` localmente.

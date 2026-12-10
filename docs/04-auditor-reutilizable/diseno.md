# Diseño

Cómo se construye el auditor que cumple los [requisitos](requisitos-analisis.md) y aplica la [métrica IUX-UX 1.0.0](../03-sistema-de-metrica/README.md).

> **Estado:** diseño. Lo marcado como **previsto** todavía no existe en este repositorio. Donde se menciona el **prototipo**, se refiere al prototipo funcional que el equipo construyó antes de esta fase (8 dimensiones, con accesibilidad incluida); este diseño es su versión limitada a UX.

## Índice

- [1. Decisiones de diseño](#1-decisiones-de-diseño)
- [2. Arquitectura](#2-arquitectura)
- [3. Flujo de una auditoría](#3-flujo-de-una-auditoría)
- [4. Modelo de datos](#4-modelo-de-datos)
- [5. Formato del informe](#5-formato-del-informe)
- [6. Agentes y skills de OpenCode](#6-agentes-y-skills-de-opencode)
- [7. Configuración de un proyecto](#7-configuración-de-un-proyecto)
- [8. Plan de pruebas](#8-plan-de-pruebas)
- [9. Trazabilidad: requisitos y diseño](#9-trazabilidad-requisitos-y-diseño)

## 1. Decisiones de diseño

| Decisión | Alternativa descartada | Por qué |
|---|---|---|
| **Reglas deterministas** para puntuar; la IA solo ayuda a lanzar y explicar | Puntuar con un modelo de lenguaje | La precisión de las herramientas de IA para UX es limitada o no está validada (02, H1 y H7); se perdería la reproducibilidad (RNF-01) |
| **Navegador real** (vista móvil y de escritorio) | Analizar solo el HTML descargado | Los *checks* de interacción, rendimiento y patrones engañosos dependen de lo que se ve y de lo que se carga |
| **Cuestionario experto guiado** dentro del flujo | Dejar fuera lo no automatizable | Carencia C4: lo que no se automatiza se acaba ignorando |
| **Catálogo de *checks* como datos** versionados | *Checks* escritos dentro del código | Reutilización (RNF-02) y versionado de la métrica (03 §10) |
| **Ejecución local** | Servicio en la nube | Privacidad (RNF-06) y auditoría de webs en `localhost` |

## 2. Arquitectura

```mermaid
flowchart TB
    subgraph Entrada
        CLI["Terminal"]
        OC["Agente de OpenCode<br/>(previsto)"]
        CI["Integración continua"]
    end
    CONF["Configuración del proyecto"] --> ORQ
    CLI --> ORQ["Orquestador"]
    OC --> ORQ
    CI --> ORQ
    CAT[("Catálogo de checks<br/>versionado")] --> ORQ
    ORQ --> NAV["Adaptador de navegador<br/>móvil y escritorio, aislado"]
    NAV --> AUTO["Analizadores automáticos<br/>U1, U3, U4, U5, U7"]
    NAV --> MET["Medidor de rendimiento<br/>LCP · INP · CLS"]
    NAV --> LEG["Legibilidad<br/>Fernández-Huerta"]
    ORQ --> CUE["Cuestionario experto<br/>16 preguntas"]
    ORQ --> SUS["Registro SUS"]
    AUTO --> PUN["Motor de puntuación<br/>(03 §4–§6)"]
    MET --> PUN
    LEG --> PUN
    CUE --> PUN
    SUS --> PUN
    PUN --> INF["Generador de informes<br/>HTML · JSON · Markdown"]
    PUN --> HIS[("Histórico")]
    INF --> SAL["Código de salida"]
```

| Componente | Responsabilidad | Requisitos |
|---|---|---|
| **Orquestador** | Lee la configuración y el catálogo, decide qué *checks* aplican y coordina el resto | RF-01, RNF-02 |
| **Adaptador de navegador** | Abre cada página en un navegador automatizado con vista móvil y de escritorio. El código del auditor se ejecuta aislado de la página, para que esta no pueda falsear las mediciones | RF-02, RNF-05 |
| **Analizadores automáticos** | Evalúan los 15 *checks* auto y guardan la evidencia (selector, valor, captura) | RF-02, RF-08 |
| **Medidor de rendimiento** | Mide LCP y CLS; intenta INP con interacciones simuladas y, si no es fiable, devuelve **desconocido** | RF-03 |
| **Legibilidad** | Extrae el texto principal y calcula el índice | RF-04 |
| **Cuestionario experto** | Presenta cada pregunta aplicable con su criterio de cumple, parcial y no cumple, y guarda las respuestas | RF-05 |
| **Registro SUS** | Recoge los 10 ítems de cada participante y calcula la puntuación | RF-06 |
| **Motor de puntuación** | Aplica las fórmulas, la cobertura y los techos de 03. **Es el único que calcula notas** | RF-07, RNF-01 |
| **Generador de informes** | Escribe los tres formatos, añade los derivados a otros auditores y las versiones | RF-08, RF-09, RF-12, RF-14 |
| **Histórico** | Guarda cada auditoría para comparar con la anterior | RF-11 |

## 3. Flujo de una auditoría

```mermaid
sequenceDiagram
    actor U as Usuario
    participant O as Orquestador
    participant N as Navegador
    participant Q as Cuestionario
    participant P as Puntuación
    participant I as Informe
    U->>O: Auditar páginas (y configuración)
    O->>O: Cargar catálogo y marcar checks que no aplican
    loop Cada página, en móvil y escritorio
        O->>N: Abrir página
        N-->>O: Checks auto, LCP/INP/CLS y texto
    end
    O->>Q: Preguntas expertas pendientes
    alt Hay evaluador
        Q-->>O: Respuestas (cumple, parcial, no cumple, no aplica)
    else Sin evaluador (por ejemplo, en CI)
        Q-->>O: Desconocido
    end
    O->>P: Resultados de todos los checks
    P-->>O: Notas, IUX, cobertura y techos
    O->>I: Generar HTML, JSON y Markdown
    I-->>U: Informe y código de salida
```

Si después se responden las preguntas pendientes, el motor **recalcula la nota sin volver a abrir las páginas**.

## 4. Modelo de datos

| Entidad | Campos |
|---|---|
| **Check** | `id`, `dimension` (U1–U7), `titulo`, `severidad` (critica, alta, media, baja), `tipo` (auto, metrica, manual), `referente` (enlace a la ficha de 01 o al hallazgo de 02), `anclas` (solo métrica: 10, 5 y 0 puntos), `pregunta` y `criterio` (solo manual), `correccion` (qué hacer y qué evitar) |
| **Resultado** | `check_id`, `pagina`, `vista` (móvil, escritorio), `valor` (cumple, parcial, no_cumple, no_aplica, desconocido), `medida` (solo métrica), `evidencias[]` (selector, valor medido, captura), `motivo` (obligatorio en no_aplica manual) |
| **Página** | `url`, `notas_dimension{}`, `iux_bruto`, `techos_aplicados[]`, `iux_final`, `cobertura`, `resultados[]`, `derivados[]` |
| **Informe** | `proyecto`, `fecha`, `version_metrica`, `version_catalogo`, `paginas[]`, `iux_sitio`, `peor_pagina`, `nivel`, `evaluadores` (número de personas que respondieron) |

Si un *check* se evalúa en móvil y en escritorio, cuenta el **peor** de los dos resultados: así el fallo puntúa una sola vez (03 §1).

## 5. Formato del informe

El informe sigue el orden en que lo lee quien decide:

1. **Cabecera:** IUX final del sitio, nivel, peor página y, si hay techo, cuál y por qué.
2. **Cobertura:** qué parte de la métrica se pudo evaluar y qué quedó desconocido.
3. **Notas por dimensión** de cada página, con su peso.
4. **Problemas ordenados por severidad:** *check*, página, evidencia, referente y corrección.
5. **Derivados** a auditor-wcag y auditor-ui, sin puntuar.
6. **Versiones** de la métrica y del catálogo, y fecha.

El JSON contiene los mismos datos que el [modelo](#4-modelo-de-datos) para que otras herramientas (por ejemplo, un panel de seguimiento) lo lean sin interpretar el HTML.

## 6. Agentes y skills de OpenCode

**Previsto.** Integración con [OpenCode](https://opencode.ai) (RF-13) usando su formato de agentes y *skills* en Markdown con *frontmatter*, en la carpeta `.opencode/` del proyecto. El formato se tomó de la documentación de OpenCode V2 ([agentes](https://v2.opencode.ai/agents.md), [skills](https://v2.opencode.ai/skills), [permisos](https://v2.opencode.ai/permissions.md)), consultada en octubre de 2026.

| Pieza | Tipo | Qué hace | Límites |
|---|---|---|---|
| `auditor-ux` | Agente primario | Recibe la petición («audita esta página»), lanza el auditor y resume el informe citando *checks* y evidencias | Solo puede ejecutar el auditor; no edita ficheros: no «arregla» la web auditada por su cuenta |
| `evaluador-heuristico` | Subagente | Conduce el cuestionario experto con la persona, una pregunta cada vez, mostrando el criterio | **Nunca responde por la persona**: la IA no sustituye el juicio experto (02, C4 y C7) |
| `metrica-iux` | *Skill* | Explica la métrica de 03, cómo leer el informe y qué significa cada techo | Solo usa el contenido de este repositorio; si algo no está, lo dice |
| `/auditar` | Comando | Atajo para lanzar `auditor-ux` con una o varias páginas | — |

Reglas comunes de los agentes: la nota la calcula siempre el motor de puntuación, nunca el modelo; si el informe no dice algo, el agente no lo inventa.

## 7. Configuración de un proyecto

Cada proyecto tiene un fichero de configuración con:

- **Nombre** del proyecto y **páginas** que se auditan.
- **Umbral** para integración continua (por defecto, 7,0: el inicio de «Buena»).
- ***Checks* que no aplican**, cada uno con su motivo (por ejemplo, «no hay formularios»). El motivo aparece en el informe.
- **Idioma** del contenido (para elegir el índice de legibilidad).

Los **pesos, las anclas y los techos no se configuran por proyecto**: forman parte de la versión de la métrica. Cambiarlos es crear una versión nueva (03 §10); así las notas de distintos proyectos son comparables.

## 8. Plan de pruebas

| ID | Prueba | Resultado esperado | Requisito |
|---|---|---|---|
| P-01 | Auditar dos veces la misma página con la misma configuración | La misma nota | RNF-01 |
| P-02 | Introducir los resultados del [ejemplo de 03](../03-sistema-de-metrica/README.md#9-ejemplo-de-cálculo-resuelto) | IUX final **8,13**, cobertura 92,7 %; con la variante de cookies, **4,9** | RF-07 |
| P-03 | Página de prueba bien diseñada, sin cuestionario | Nota bruta alta, limitada a 8,9 por T2 | RF-07 |
| P-04 | Página de prueba con fallos sembrados de cada dimensión | Todos detectados, con su evidencia | RF-02, RF-08 |
| P-05 | Página con patrones engañosos (cookies sin «Rechazar», casillas premarcadas, cuenta atrás falsa) | Fallan los *checks* de U7 y se aplica T1 | RF-02, RF-07 |
| P-06 | Página hostil que intenta alterar las mediciones o redirigir a una red interna | No consigue falsear la nota; la redirección se bloquea | RNF-05 |
| P-07 | Página que no termina de cargar | Se corta por tiempo y el resto de páginas sigue | RNF-04 |
| P-08 | Quitar el dato de INP | La nota es la misma que sin ese *check* y la cobertura baja | RF-03, 03 §1 |
| P-09 | Página con fallos de contraste y de etiquetas ARIA | Aparecen como **derivados**; la nota no cambia | RF-12 |
| P-10 | Auditar el propio informe HTML | Supera la métrica | RNF-08 |

**Lo que ya está probado.** El prototipo del equipo (con 8 dimensiones) pasaba pruebas equivalentes a P-01 y P-03 a P-07 con cinco páginas de prueba (buena, con fallos sembrados, con trampas, maliciosa y con un bucle infinito), y reproducía su propio ejemplo de cálculo. Al limitar la métrica a UX hay que repetirlas con el catálogo nuevo y añadir P-02, P-08 y P-09.

## 9. Trazabilidad: requisitos y diseño

| Requisito | Componente que lo cumple | Prueba |
|---|---|---|
| RF-01 | Orquestador | P-01 |
| RF-02 | Adaptador de navegador, analizadores automáticos | P-04, P-05 |
| RF-03 | Medidor de rendimiento | P-08 |
| RF-04 | Legibilidad | P-04 |
| RF-05 | Cuestionario experto; subagente `evaluador-heuristico` | P-02, P-03 |
| RF-06 | Registro SUS | P-02 |
| RF-07 | Motor de puntuación | P-02, P-03, P-05 |
| RF-08 | Analizadores, generador de informes | P-04 |
| RF-09 | Generador de informes | P-04 |
| RF-10 | Generador de informes (código de salida) | P-03 |
| RF-11 | Histórico | P-01 |
| RF-12 | Generador de informes (derivados) | P-09 |
| RF-13 | Agente `auditor-ux`, *skill* `metrica-iux`, comando `/auditar` | Prueba manual en OpenCode |
| RF-14 | Generador de informes (versiones) | P-01 |
| RNF-01 | Motor de puntuación determinista | P-01, P-02 |
| RNF-02 | Catálogo de *checks* como datos | Añadir un *check* sin tocar el motor |
| RNF-05 | Adaptador de navegador aislado | P-06 |
| RNF-08 | Generador de informes | P-10 |

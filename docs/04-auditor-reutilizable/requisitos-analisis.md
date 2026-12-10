# Requisitos y análisis

Qué tiene que hacer el auditor para aplicar la [métrica IUX-UX 1.0.0](../03-sistema-de-metrica/README.md) de forma reutilizable sobre cualquier sitio. Cada requisito se traza a la métrica (03) o a una carencia del [estado del arte](../02-sota/README.md#3-carencias-y-decisiones-que-justifican) (02).

## Índice

- [1. Objetivo y alcance](#1-objetivo-y-alcance)
- [2. Actores](#2-actores)
- [3. Casos de uso](#3-casos-de-uso)
- [4. Requisitos funcionales](#4-requisitos-funcionales)
- [5. Requisitos no funcionales](#5-requisitos-no-funcionales)
- [6. Entradas y salidas](#6-entradas-y-salidas)
- [7. Límites y riesgos](#7-límites-y-riesgos)

## 1. Objetivo y alcance

El auditor recibe una o varias páginas, ejecuta los *checks* de la métrica, guía a una persona por las preguntas que no se pueden automatizar y entrega una nota de 0 a 10 con la explicación de cada punto perdido.

**Fuera de alcance:** la conformidad con WCAG y el diseño visual (los evalúan [auditor-wcag](https://github.com/Digital2DAMLaboral/auditor-wcag) y [auditor-ui](https://github.com/Digital2DAMLaboral/auditor-ui)), la madurez del equipo y cualquier asesoramiento jurídico.

## 2. Actores

| Actor | Qué necesita |
|---|---|
| **Desarrollador/a** | Auditar su web, incluso en local, antes de subir cambios, y saber qué corregir primero |
| **Evaluador/a UX** | Responder el cuestionario experto con criterios claros y registrar la prueba con usuarios (SUS) |
| **Pipeline de integración continua** | Ejecutar la auditoría sin intervención y fallar si la nota baja de un umbral |
| **Profesor/a o cliente** | Leer el informe y la evolución de la nota sin conocer la herramienta |
| **Agente de OpenCode** | Lanzar la auditoría a petición del usuario y explicar el resultado sin inventar nada |

## 3. Casos de uso

```mermaid
flowchart LR
    DEV(["Desarrollador/a"]) --> CU1["CU-01 Auditar una web"]
    DEV --> CU7["CU-07 Auditar desde OpenCode"]
    UX(["Evaluador/a UX"]) --> CU2["CU-02 Responder el cuestionario experto"]
    UX --> CU3["CU-03 Registrar una prueba SUS"]
    CI(["Pipeline CI"]) --> CU4["CU-04 Bloquear un cambio si la nota baja"]
    LEC(["Profesor/a o cliente"]) --> CU5["CU-05 Consultar informe y evolución"]
    RES(["Responsable del proyecto"]) --> CU6["CU-06 Configurar el proyecto"]
    CU7 --> CU1
    CU1 -. incluye .-> CU2
```

| ID | Caso de uso | Actor | Flujo principal | Resultado |
|---|---|---|---|---|
| CU-01 | Auditar una web | Desarrollador/a | Indica una o varias páginas → el auditor abre cada una en móvil y escritorio, ejecuta los *checks* automáticos y de métrica, y calcula la nota | Informe con IUX, nivel, cobertura y problemas |
| CU-02 | Responder el cuestionario experto | Evaluador/a UX | El auditor presenta cada pregunta aplicable con su criterio → la persona responde cumple, parcial, no cumple o no aplica, con un comentario → se recalcula la nota sin volver a auditar | Preguntas manuales evaluadas; cobertura mayor |
| CU-03 | Registrar una prueba SUS | Evaluador/a UX | Introduce las respuestas de los participantes (10 ítems cada uno) | U6 con datos |
| CU-04 | Bloquear un cambio si la nota baja | Pipeline CI | Ejecuta CU-01 sin preguntas → compara con el umbral | Código de salida 0 (supera) o distinto de 0 (no supera) |
| CU-05 | Consultar informe y evolución | Profesor/a o cliente | Abre el informe HTML o el histórico | Nota, explicación y tendencia |
| CU-06 | Configurar el proyecto | Responsable | Define páginas, umbral y *checks* que no aplican, en un fichero de configuración | Auditorías repetibles del mismo proyecto |
| CU-07 | Auditar desde OpenCode | Desarrollador/a | Pide al agente «audita esta página» → el agente ejecuta CU-01 y resume el informe citando los *checks* | Resumen fiel al informe, sin notas inventadas |

## 4. Requisitos funcionales

| ID | Requisito | Prioridad | Se traza a |
|---|---|---|---|
| RF-01 | Auditar una URL `http(s)`, una dirección local (`localhost`) o un fichero HTML; una o varias páginas del mismo sitio | Alta | 03 §6 (varias páginas) |
| RF-02 | Ejecutar los 15 *checks* automáticos en un navegador real, en vista móvil y de escritorio | Alta | 03 §3 (tipo auto) |
| RF-03 | Medir LCP, INP y CLS; si INP no se puede provocar de forma fiable, marcarlo como **desconocido** | Alta | 03 §3 U2 y §4 (tramos) |
| RF-04 | Calcular la legibilidad del texto principal con el índice Fernández-Huerta (español) | Media | 03 §3 U3 (LEN-LEGIBILIDAD) |
| RF-05 | Guiar el cuestionario experto de 16 preguntas, con el criterio de cada respuesta, y guardar las respuestas para reutilizarlas | Alta | 03 §3 (tipo manual); carencia C4 |
| RF-06 | Calcular la puntuación SUS a partir de las respuestas de los participantes | Baja | 03 §3 U6 |
| RF-07 | Calcular notas de dimensión, IUX, cobertura y techos **exactamente** como en 03 §4–§6 | Alta | 03 §4–§6 |
| RF-08 | Para cada problema, indicar *check*, severidad, referente, evidencia (selector, valor medido o captura) y corrección propuesta | Alta | 03 §1 (trazable); carencia C6 |
| RF-09 | Generar el informe en HTML (personas), JSON (máquinas) y Markdown (pull requests) | Alta | Carencias C6 y C8 |
| RF-10 | Devolver un código de salida distinto de 0 si el IUX final es menor que el umbral configurado | Media | Carencia C8 |
| RF-11 | Guardar el histórico de auditorías y comparar con la anterior | Baja | Carencia C8 |
| RF-12 | Listar como **derivados**, sin puntuar, los problemas que corresponden a auditor-wcag o auditor-ui | Media | 03 §11 |
| RF-13 | Ofrecer un agente y una *skill* de OpenCode para lanzar la auditoría y explicar el informe | Media | README del proyecto (pensado para OpenCode) |
| RF-14 | Indicar en el informe la versión de la métrica y del catálogo de *checks* | Alta | 03 §10 |

## 5. Requisitos no funcionales

| ID | Requisito | Se traza a |
|---|---|---|
| RNF-01 · Reproducibilidad | Misma página, misma configuración y misma versión → misma nota. Nada de puntuar con un modelo de lenguaje | 03 §1; carencia C7 |
| RNF-02 · Reutilización | La configuración de cada proyecto va en un fichero; los *checks* son datos (catálogo versionado), y añadir uno no exige cambiar el motor de puntuación | 03 §10 |
| RNF-03 · Trazabilidad | Cada punto perdido apunta a un *check*, su referente y su evidencia | 03 §1 |
| RNF-04 · Rendimiento | Parte automática de una página en menos de 60 segundos (objetivo) | Carencia C8 |
| RNF-05 · Seguridad | La página auditada se trata como **no confiable**: el código del auditor que se ejecuta en el navegador no puede ser alterado por la página, y no se siguen redirecciones a redes internas salvo que se pida auditar en local | — (riesgo propio de la herramienta) |
| RNF-06 · Privacidad | Todo se ejecuta en el equipo del usuario; no se envían datos a servicios externos ni se rastrea a nadie | Principios del [README](../../README.md#principios) |
| RNF-07 · Portabilidad | Windows, Linux y macOS | Uso en clase |
| RNF-08 · Informe usable | El informe HTML debe superar la propia métrica (predicar con el ejemplo) | 03 |

## 6. Entradas y salidas

| | Qué | Obligatorio |
|---|---|---|
| **Entrada** | Páginas a auditar (URL, local o fichero) | Sí |
| **Entrada** | Configuración del proyecto: nombre, umbral, *checks* que no aplican con su motivo | No (hay valores por defecto) |
| **Entrada** | Respuestas del cuestionario experto | No (sin ellas, las preguntas son desconocidas y actúa el techo T2) |
| **Entrada** | Respuestas SUS de los participantes | No (sin ellas, U6 no cuenta) |
| **Salida** | Informe HTML, JSON y Markdown: IUX final y bruto, nivel, notas por dimensión, techos aplicados, cobertura, problemas por severidad, derivados a otros auditores y versiones | Sí |
| **Salida** | Código de salida para integración continua | Sí |
| **Salida** | Entrada en el histórico | Sí |

## 7. Límites y riesgos

| Riesgo o límite | Impacto | Mitigación |
|---|---|---|
| Webs que bloquean navegadores automáticos o están detrás de un inicio de sesión | No se puede auditar o se audita otra página | Se informa del error y la página no se puntúa; auditar en local o con una página pública equivalente |
| INP no se puede medir sin interacciones reales | U2 tiene menos datos | Desconocido no penaliza (03 §1) y se declara en la cobertura |
| Un *check* automático da un falso positivo (por ejemplo, detectar «urgencia» en un texto que la desaconseja) | Nota injustamente baja | Cada problema lleva su evidencia; el evaluador puede marcarlo como «no aplica» con su motivo, que queda en el informe |
| El evaluador experto es una sola persona | Sesgo: un evaluador encuentra una parte de los problemas ([ficha 02](../01-estandares-y-referentes/fichas/02-nielsen-severidad.md)) | Preguntas con criterio explícito; se recomiendan 3–5 evaluadores y el informe indica cuántos respondieron |
| Las normas cambian (DSA, AEPD, Reglamento de IA) | *Checks* desactualizados | Versionado de la métrica (03 §10) y fecha de consulta en las fuentes |
| Se lee la nota como un dictamen legal | Decisiones equivocadas | El informe dice que es una evaluación de UX, no asesoramiento jurídico |

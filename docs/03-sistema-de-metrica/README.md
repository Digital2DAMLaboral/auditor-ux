# 03 — Sistema de métrica

Métrica de puntuación de 0 a 10, diseñada a partir de [01](../01-estandares-y-referentes/README.md) y [02](../02-sota/README.md): el **Índice de Experiencia de Usuario (IUX)**.

**Versión de la métrica: IUX-UX 1.0.0.** Cada informe indica la versión con la que se calculó.

## Índice

- [1. Principios](#1-principios)
- [2. Dimensiones y pesos](#2-dimensiones-y-pesos)
- [3. Checks de cada dimensión](#3-checks-de-cada-dimensión)
- [4. Cómo se puntúa cada check](#4-cómo-se-puntúa-cada-check)
- [5. Nota de cada dimensión](#5-nota-de-cada-dimensión)
- [6. Índice global, cobertura y techos](#6-índice-global-cobertura-y-techos)
- [7. Escala de interpretación](#7-escala-de-interpretación)
- [8. Premortem: antes de fijar los pesos](#8-premortem-antes-de-fijar-los-pesos)
- [9. Ejemplo de cálculo resuelto](#9-ejemplo-de-cálculo-resuelto)
- [10. Versión de la métrica y cómo cambiarla](#10-versión-de-la-métrica-y-cómo-cambiarla)
- [11. Qué no mide esta métrica](#11-qué-no-mide-esta-métrica)

## 1. Principios

| Principio | Qué significa | De dónde sale |
|---|---|---|
| **Reproducible** | Misma web, misma configuración y misma versión de la métrica → misma nota. No hay juicios «a ojo» en el cálculo | [ISO/IEC 25040](../01-estandares-y-referentes/fichas/07-iso-iec-25040.md) (proceso de evaluación repetible); carencia C7 de [02](../02-sota/README.md#3-carencias-y-decisiones-que-justifican) |
| **`unknown` no es fallo** | Lo que no se puede medir se declara como **desconocido**, no resta puntos y se muestra en la **cobertura** | Carencia C4 de 02; [instrumentos de percepción](../01-estandares-y-referentes/fichas/16-instrumentos-de-percepcion.md) (sin usuarios, el resultado es desconocido) |
| **Un fallo puntúa una sola vez** | Cada *check* pertenece a una sola dimensión | Reglas de la fase en [AGENTS.md](../../AGENTS.md) |
| **Trazable** | Cada *check*, peso, umbral y techo cita su referente de 01 o su hallazgo de 02 | [Criterio de selección](../01-estandares-y-referentes/criterio-de-seleccion.md#trazabilidad-hacia-la-fase-03) |
| **Honesta con sus límites** | Si faltan pruebas que solo puede hacer una persona, la nota no puede llegar a «Excelente» | Hallazgos H1, H7 y H8 de 02 |

```mermaid
flowchart LR
    C["Checks<br/>(auto, métrica, manual)"] --> R["Resultado de cada check<br/>1 · 0,5 · 0 · no aplica · desconocido"]
    R --> D["Nota de cada dimensión<br/>media ponderada por severidad"]
    D --> G["IUX<br/>media ponderada por dimensión"]
    G --> T{"Techos"}
    T --> N["Nota final y nivel"]
    R -. desconocido .-> CB["Cobertura"]
    CB -.-> T
```

## 2. Dimensiones y pesos

| Dimensión | Peso | % si todas tienen datos | Qué cubre | Referentes (01) y hallazgos (02) |
|---|---|---|---|---|
| **U1** Interacción y control | 15 | 20,0 % | Que el usuario entienda qué puede hacer, controle lo que pasa y no tenga que pensar | [Nielsen](../01-estandares-y-referentes/fichas/01-nielsen-10-heuristicas.md), [ISO 9241-110](../01-estandares-y-referentes/fichas/04-iso-9241-110.md), [Krug](../01-estandares-y-referentes/fichas/19-krug.md), [Laws of UX](../01-estandares-y-referentes/fichas/11-laws-of-ux.md) |
| **U2** Rendimiento percibido | 15 | 20,0 % | Que la página cargue, responda y no salte | [Core Web Vitals](../01-estandares-y-referentes/fichas/20-core-web-vitals.md), umbral de Doherty ([Laws of UX](../01-estandares-y-referentes/fichas/11-laws-of-ux.md)); H6 |
| **U3** Contenido y lenguaje claro | 10 | 13,3 % | Que el texto se entienda y no sobre | [Lenguaje claro](../01-estandares-y-referentes/fichas/14-plain-language-ux-writing.md), Nielsen H2 y H8, Krug |
| **U4** Formularios y errores | 10 | 13,3 % | Que rellenar datos sea fácil y los errores se eviten o se corrijan | Nielsen H5 y H9, [ISO 9241-110](../01-estandares-y-referentes/fichas/04-iso-9241-110.md), [Baymard](../01-estandares-y-referentes/fichas/12-baymard.md), Krug |
| **U5** Navegación y arquitectura de la información | 10 | 13,3 % | Que se sepa dónde se está y cómo llegar a lo que se busca | [Arquitectura de la información](../01-estandares-y-referentes/fichas/13-arquitectura-de-informacion.md), Krug, Laws of UX, Nielsen H6 y H10 |
| **U6** Satisfacción percibida *(opcional)* | 5 | 6,7 % | Qué opinan usuarios reales | [SUS](../01-estandares-y-referentes/fichas/16-instrumentos-de-percepcion.md), [ISO 9241-11](../01-estandares-y-referentes/fichas/03-iso-9241-11.md) |
| **U7** Ética, privacidad y patrones engañosos | 10 | 13,3 % | Que la interfaz no engañe, no presione y respete el consentimiento | [Patrones engañosos](../01-estandares-y-referentes/fichas/17-etica-patrones-oscuros.md), [transparencia de la IA](../01-estandares-y-referentes/fichas/21-transparencia-ia.md); H2, H3, H4, H5 |
| **Total** | **75** | 100 % | | |

**Por qué estos pesos.**

- **U1 y U2 pesan más (15)** porque afectan a **todas las tareas de todas las páginas**: son la eficacia y la eficiencia de [ISO 9241-11](../01-estandares-y-referentes/fichas/03-iso-9241-11.md). Un problema de interacción o una página lenta se sufre en cada visita; uno de formularios, solo al rellenar uno.
- **U3, U4 y U5 (10)** afectan a partes concretas del producto: el contenido, los formularios y la navegación.
- **U6 pesa poco (5) y es opcional** porque exige una prueba con usuarios. Sin ella, U6 es desconocida y **no cuenta** en la media: no penaliza.
- **U7 (10)** pesa como las dimensiones de tarea porque sus fallos dañan al usuario aunque la tarea se complete, y son los que la Comisión Europea y la AEPD ya persiguen (H3, H4, H5).
- **Continuidad con el prototipo del equipo.** Son los mismos pesos relativos que estas dimensiones tenían en el IUX v2 del prototipo. Se han quitado la accesibilidad técnica y el diseño visual (frontera con los otros auditores), y el denominador pasa a 75. Así las notas de ambos son comparables en las dimensiones comunes.
- Los pesos son **relativos**: la nota divide por la suma de los pesos de las dimensiones con datos, de modo que no hace falta que sumen 100.

## 3. Checks de cada dimensión

36 *checks*: 15 se comprueban solos (**auto**), 5 son medidas continuas (**métrica**) y 16 son preguntas del **cuestionario experto** (**manual**). Cada *check* está en una sola dimensión.

### U1. Interacción y control

| ID | Qué comprueba | Severidad | Tipo | Referente |
|---|---|---|---|---|
| INT-ENLACES-DISTINGUIBLES | Lo que es clicable se ve que es clicable | alta | auto | Krug, cap. 3; Nielsen H6 |
| INT-ACCION-PRINCIPAL | Hay una acción principal clara en la primera pantalla, sin varias compitiendo | media | auto | Ley de Hick; Nielsen H8 |
| MAN-ESTADO-SISTEMA | El sistema informa de lo que está pasando (H1) | alta | manual | Nielsen H1; ISO 9241-110 (autodescripción) |
| MAN-CONTROL-LIBERTAD | Se puede deshacer, cancelar y salir (H3) | alta | manual | Nielsen H3; ISO 9241-110 (controlabilidad) |
| MAN-CONSISTENCIA | Sigue las convenciones y es coherente consigo mismo (H4) | media | manual | Nielsen H4; ley de Jakob |
| MAN-FLEXIBILIDAD | Ofrece atajos a quien ya conoce el producto (H7) | baja | manual | Nielsen H7; Tognazzini |
| MAN-KRUG-EVIDENTE | «No me hagas pensar»: cada página es evidente por sí misma | alta | manual | Krug, cap. 1–2 |
| MAN-KRUG-BUENA-VOLUNTAD | No gasta la buena voluntad del usuario | media | manual | Krug, cap. 11 |

### U2. Rendimiento percibido

| ID | Qué comprueba | Severidad | Tipo | Referente |
|---|---|---|---|---|
| PERF-LCP | Carga del contenido principal (LCP) | alta | métrica | Core Web Vitals |
| PERF-INP | Respuesta a la interacción (INP). Si no se puede provocar una interacción fiable, es **desconocido** | alta | métrica | Core Web Vitals; umbral de Doherty |
| PERF-CLS | Estabilidad visual (CLS) | alta | métrica | Core Web Vitals |

### U3. Contenido y lenguaje claro

| ID | Qué comprueba | Severidad | Tipo | Referente |
|---|---|---|---|---|
| LEN-LEGIBILIDAD | Legibilidad del texto principal (índice Fernández-Huerta en español) | media | métrica | Lenguaje claro |
| LEN-PALABRAS-INNECESARIAS | Sin texto de bienvenida ni instrucciones de relleno al principio | baja | auto | Krug, cap. 5 |
| MAN-LENGUAJE-USUARIO | Usa las palabras del usuario, no las de la organización (H2) | media | manual | Nielsen H2; lenguaje claro |
| MAN-INFO-RELEVANTE | Solo muestra la información relevante (H8) | media | manual | Nielsen H8 |

### U4. Formularios y errores

| ID | Qué comprueba | Severidad | Tipo | Referente |
|---|---|---|---|---|
| FORM-OBLIGATORIOS | Los campos obligatorios se indican a la vista antes de enviar | alta | auto | Nielsen H5; Baymard |
| FORM-FORMATO-LIBRE | Acepta los datos escritos a la manera del usuario (espacios, guiones, mayúsculas) | media | auto | Krug, cap. 11; ley de Postel |
| MAN-PREVENCION-ERRORES | Previene los errores antes de que ocurran (H5) | alta | manual | Nielsen H5; ISO 9241-110 (tolerancia a errores) |
| MAN-RECUPERACION-ERRORES | Los mensajes de error dicen qué pasó, por qué y cómo arreglarlo (H9) | alta | manual | Nielsen H9; lenguaje claro |

### U5. Navegación y arquitectura de la información

| ID | Qué comprueba | Severidad | Tipo | Referente |
|---|---|---|---|---|
| NAV-PRUEBA-TRONCO | Prueba del tronco: qué sitio es, qué página y cuáles son las secciones | alta | auto | Krug, cap. 6 |
| NAV-MENU | Los menús tienen un número de opciones razonable (≤ 7) | media | auto | Leyes de Hick y Miller |
| NAV-ENLACES-ROTOS | Los enlaces internos llevan a un destino que existe | media | auto | ISO 9241-11 (eficacia) |
| NAV-ETIQUETAS-ENLACES | El texto de cada enlace dice adónde lleva («Ver horarios», no «Pulse aquí») | media | auto | Arquitectura de la información (etiquetado) |
| MAN-RECONOCER | Reconocer antes que recordar (H6) | media | manual | Nielsen H6; ley de Miller |
| MAN-AYUDA | La ayuda existe y se encuentra (H10) | baja | manual | Nielsen H10 |
| MAN-KRUG-PORTADA | La portada explica en segundos qué es el sitio | media | manual | Krug, cap. 7 |

### U6. Satisfacción percibida

| ID | Qué comprueba | Severidad | Tipo | Referente |
|---|---|---|---|---|
| SAT-SUS | Puntuación SUS (0–100) de una prueba con al menos 5 usuarios | alta | métrica | SUS; test de usabilidad (5 usuarios) |

### U7. Ética, privacidad y patrones engañosos

| ID | Qué comprueba | Severidad | Tipo | Referente |
|---|---|---|---|---|
| ETI-COOKIES-RECHAZO | «Rechazar» está en la primera capa, al mismo nivel que «Aceptar» | crítica | auto | AEPD (H5) |
| ETI-PRESELECCION | No hay casillas de consentimiento marcadas de antemano | crítica | auto | Patrones engañosos (acción forzada) |
| ETI-RASTREO-PREVIO | No se cargan rastreadores antes de consentir | crítica | auto | AEPD (H5) |
| ETI-CONFIRMSHAMING | Rechazar no se presenta con textos que culpabilizan | alta | auto | Patrones engañosos (*confirmshaming*) |
| ETI-URGENCIA | Sin cuentas atrás ni escasez falsas | media | auto | Barrido de la Comisión (H3) |
| ETI-DISENO-ADICTIVO | Sin scroll infinito sin pie alcanzable, reproducción automática ni petición de notificaciones push al cargar | alta | auto | Actuaciones del DSA (H4) |
| MAN-COSTES-OCULTOS | El precio total y las condiciones se ven desde el principio | alta | manual | Barrido de la Comisión (H3); patrones engañosos (costes ocultos) |
| MAN-CANCELACION | Darse de baja es tan fácil como darse de alta | alta | manual | Patrones engañosos (*roach motel*) |
| MAN-IA-TRANSPARENCIA | Si hay un asistente de IA, lo dice con claridad en la primera interacción, explica qué puede hacer y ofrece contacto humano | alta | manual | Reglamento de IA, art. 50 (H2); guías persona-IA |

## 4. Cómo se puntúa cada check

### Severidad → peso

La severidad sigue la escala de [Nielsen](../01-estandares-y-referentes/fichas/02-nielsen-severidad.md) (1 cosmético, 2 menor, 3 mayor, 4 catastrófico):

| Severidad | Peso *w* | Equivale en Nielsen a | Criterio |
|---|---|---|---|
| crítica | 4 | 4 · catastrófico | Impide completar la tarea o invalida el consentimiento del usuario |
| alta | 3 | 3 · mayor | Dificulta seriamente la tarea |
| media | 2 | 2 · menor | Molestia evidente que el usuario supera con esfuerzo |
| baja | 1 | 1 · cosmético | Detalle de pulido |

### Resultado de un check

| Resultado | Valor *r* | Cuándo |
|---|---|---|
| Cumple | 1 | Se cumple del todo |
| Cumple parcialmente | 0,5 | En los *checks* que cuentan elementos: al menos el **90 %** de los elementos está bien. En los manuales: lo decide el evaluador con la pregunta guiada |
| No cumple | 0 | En el resto de casos |
| No aplica | — | El *check* no tiene sentido en ese producto (no hay formularios, no hay IA…). **Se excluye** |
| Desconocido | — | No se pudo medir o la pregunta experta está sin responder. **Se excluye y se declara** en la cobertura |

> **Decisión del equipo (revisable):** el 90 % evita que un solo elemento entre cincuenta hunda el *check*, y deja «cumple» solo para el 100 %. No viene de una norma; se revisará con los datos de las primeras auditorías y cualquier cambio sube la versión de la métrica.

### Checks de tipo métrica: puntuación por tramos

Se puntúan de 0 a 10 con tres anclas e interpolación lineal entre ellas; el resultado es *r* = puntos / 10.

| Check | 10 puntos | 5 puntos | 0 puntos | Justificación |
|---|---|---|---|---|
| PERF-LCP | ≤ 2,5 s | 4,0 s | ≥ 6,0 s | 10 = «bueno» y 5 = límite de «deficiente» de [Core Web Vitals](../01-estandares-y-referentes/fichas/20-core-web-vitals.md) |
| PERF-INP | ≤ 200 ms | 500 ms | ≥ 750 ms | Ídem |
| PERF-CLS | ≤ 0,10 | 0,25 | ≥ 0,375 | Ídem |
| LEN-LEGIBILIDAD | ≥ 70 | 60 | ≤ 50 | Escala habitual del índice Fernández-Huerta: 70 «bastante fácil», 60 «normal», 50 «bastante difícil». `TODO(fuente)`: el equipo no ha localizado en línea la publicación original (Fernández Huerta, 1959) |
| SAT-SUS | — | — | — | Nota de U6 = SUS / 10 (por ejemplo, SUS 72 → 7,2) |

**Regla del 0:** el ancla de 0 puntos está en **1,5 veces el límite de «deficiente»**. Es una decisión del equipo para que la nota siga bajando por encima de ese límite en lugar de caer de golpe.

```text
Si el valor está entre el ancla de 10 (A10) y la de 5 (A5):
    puntos = 10 − 5 × (valor − A10) / (A5 − A10)
Si está entre la de 5 (A5) y la de 0 (A0):
    puntos = 5 − 5 × (valor − A5) / (A0 − A5)
```

## 5. Nota de cada dimensión

```text
Nota(U) = 10 × Σ (wᵢ × rᵢ) / Σ wᵢ          sumando solo los checks evaluados de U
```

Si todos los *checks* de una dimensión son «no aplica» o «desconocido», la dimensión queda **sin datos** y no entra en el índice.

## 6. Índice global, cobertura y techos

```text
IUX bruto = Σ (Pesoₖ × Nota(Uₖ)) / Σ Pesoₖ        sumando solo las dimensiones con datos
IUX final = mín(IUX bruto, techos que apliquen)
Cobertura = Σ w de los checks evaluados / Σ w de los checks aplicables
```

Se calcula con todos los decimales y se redondea a **dos decimales** solo al final.

**Varias páginas del mismo sitio.** Cada página tiene su IUX final (con sus techos). El IUX del sitio es la **media aritmética** de los IUX finales de las páginas, y el informe muestra también la **peor página**, para que una buena portada no tape un formulario roto.

| Techo | Condición | Nota máxima | Justificación |
|---|---|---|---|
| **T1 · Fallo crítico** | Algún *check* de severidad crítica en «no cumple» | **4,9** (Deficiente) | Un problema catastrófico en la escala de [Nielsen](../01-estandares-y-referentes/fichas/02-nielsen-severidad.md) no se compensa con el resto: hay que arreglarlo antes de publicar |
| **T2 · Excelente solo con evaluación completa** | Cobertura < 90 %, **o** alguna pregunta experta aplicable sin responder, **o** algún *check* alto o crítico en «no cumple» o «parcial» | **8,9** (Buena) | La automatización no ve una parte de los problemas (H8) y la precisión de las herramientas con IA es limitada (H1, H7): no se puede dar «Excelente» sin revisión humana |

El informe dice siempre qué techo se aplicó y por qué.

## 7. Escala de interpretación

| IUX | Nivel | Interpretación |
|---|---|---|
| 9,00 – 10 | Excelente | Referente de buena práctica; evaluación completa sin problemas graves |
| 7,00 – 8,99 | Buena | Experiencia sólida, con mejoras menores |
| 5,00 – 6,99 | Aceptable | Usable, pero con problemas que afectan a parte de los usuarios |
| 3,00 – 4,99 | Deficiente | Problemas graves o un fallo crítico |
| 0 – 2,99 | Crítica | La experiencia impide usar el producto con normalidad |

Los cortes son una decisión del equipo, alineada con los techos: T1 lleva a «Deficiente» y T2 deja la nota en «Buena».

## 8. Premortem: antes de fijar los pesos

Ejercicio previo a cerrar los pesos: *«Ha pasado un año y la métrica ha fracasado. ¿Por qué?»*

| Cómo podría fracasar | Qué se ha decidido para evitarlo |
|---|---|
| Una web rápida y bonita saca buena nota aunque engañe al usuario | U7 pesa como las dimensiones de tarea, y sus fallos críticos activan T1 |
| La nota sube porque se mide poco: lo desconocido no resta | La cobertura se publica siempre, y T2 impide «Excelente» por debajo del 90 % |
| Los pesos parecen arbitrarios y la nota cambia mucho con ellos | Análisis de sensibilidad en el [ejemplo](#9-ejemplo-de-cálculo-resuelto): con todos los pesos iguales, el nivel no cambia |
| Dos auditores puntúan distinto la misma web | Reglas deterministas para lo automático; preguntas guiadas con criterio de «cumple/parcial» para lo manual; la versión de la métrica va en el informe |
| Se solapa con auditor-wcag o auditor-ui y un mismo fallo resta en dos sitios | Accesibilidad técnica y diseño visual quedan fuera ([apartado 11](#11-qué-no-mide-esta-métrica)) |
| La nota se usa para decidir sin mirar los problemas | Cada punto perdido apunta a un *check*, su evidencia y su referente; el informe lista los problemas por severidad |

## 9. Ejemplo de cálculo resuelto

**Caso:** la web de reservas de un restaurante (una página con formulario). Sin prueba con usuarios y sin asistente de IA. El evaluador experto ha respondido todas las preguntas que aplican.

### Paso 1 · Resultado de cada check y nota de cada dimensión

**U1 · Interacción y control (peso 15)**

| Check | w | Resultado | r | w × r |
|---|---|---|---|---|
| INT-ENLACES-DISTINGUIBLES | 3 | Cumple | 1 | 3 |
| INT-ACCION-PRINCIPAL | 2 | Parcial («Reservar» y «Ver carta» compiten) | 0,5 | 1 |
| MAN-ESTADO-SISTEMA | 3 | Cumple | 1 | 3 |
| MAN-CONTROL-LIBERTAD | 3 | Cumple | 1 | 3 |
| MAN-CONSISTENCIA | 2 | Cumple | 1 | 2 |
| MAN-FLEXIBILIDAD | 1 | No aplica (una sola tarea) | — | — |
| MAN-KRUG-EVIDENTE | 3 | Cumple | 1 | 3 |
| MAN-KRUG-BUENA-VOLUNTAD | 2 | Parcial | 0,5 | 1 |
| **Suma** | **18** | | | **16** |

Nota(U1) = 10 × 16 / 18 = **8,89**

**U2 · Rendimiento percibido (peso 15)**

| Check | w | Medida | Puntos | r | w × r |
|---|---|---|---|---|---|
| PERF-LCP | 3 | 3,1 s | 10 − 5 × (3,1 − 2,5) / (4,0 − 2,5) = 8,0 | 0,8 | 2,4 |
| PERF-INP | 3 | Desconocido (no se pudo simular la interacción) | — | — | — |
| PERF-CLS | 3 | 0,05 | 10 | 1 | 3 |
| **Suma** | **6** | | | | **5,4** |

Nota(U2) = 10 × 5,4 / 6 = **9,00**

**U3 · Contenido y lenguaje claro (peso 10)**

| Check | w | Resultado | r | w × r |
|---|---|---|---|---|
| LEN-LEGIBILIDAD | 2 | Índice 64 → 5 + 5 × (64 − 60) / (70 − 60) = 7,0 puntos | 0,7 | 1,4 |
| LEN-PALABRAS-INNECESARIAS | 1 | No cumple (párrafo de bienvenida) | 0 | 0 |
| MAN-LENGUAJE-USUARIO | 2 | Cumple | 1 | 2 |
| MAN-INFO-RELEVANTE | 2 | Cumple | 1 | 2 |
| **Suma** | **7** | | | **5,4** |

Nota(U3) = 10 × 5,4 / 7 = **7,71**

**U4 · Formularios y errores (peso 10)**

| Check | w | Resultado | r | w × r |
|---|---|---|---|---|
| FORM-OBLIGATORIOS | 3 | No cumple (2 de 5 indicados: 40 %) | 0 | 0 |
| FORM-FORMATO-LIBRE | 2 | No cumple (el teléfono rechaza espacios) | 0 | 0 |
| MAN-PREVENCION-ERRORES | 3 | Cumple | 1 | 3 |
| MAN-RECUPERACION-ERRORES | 3 | Parcial | 0,5 | 1,5 |
| **Suma** | **11** | | | **4,5** |

Nota(U4) = 10 × 4,5 / 11 = **4,09**

**U5 · Navegación y arquitectura de la información (peso 10)**

| Check | w | Resultado | r | w × r |
|---|---|---|---|---|
| NAV-PRUEBA-TRONCO | 3 | Cumple | 1 | 3 |
| NAV-MENU | 2 | Cumple (5 opciones) | 1 | 2 |
| NAV-ENLACES-ROTOS | 2 | Cumple | 1 | 2 |
| NAV-ETIQUETAS-ENLACES | 2 | Parcial (13 de 14: 92,9 % ≥ 90 %) | 0,5 | 1 |
| MAN-RECONOCER | 2 | Cumple | 1 | 2 |
| MAN-AYUDA | 1 | Cumple | 1 | 1 |
| MAN-KRUG-PORTADA | 2 | Cumple | 1 | 2 |
| **Suma** | **14** | | | **13** |

Nota(U5) = 10 × 13 / 14 = **9,29**

**U6 · Satisfacción percibida (peso 5):** SAT-SUS desconocido (no hubo prueba) → **sin datos**; no entra en el índice.

**U7 · Ética, privacidad y patrones engañosos (peso 10)**

| Check | w | Resultado | r | w × r |
|---|---|---|---|---|
| ETI-COOKIES-RECHAZO | 4 | Parcial («Rechazar» está en la primera capa, pero como enlace pequeño) | 0,5 | 2 |
| ETI-PRESELECCION | 4 | Cumple | 1 | 4 |
| ETI-RASTREO-PREVIO | 4 | Cumple | 1 | 4 |
| ETI-CONFIRMSHAMING | 3 | Cumple | 1 | 3 |
| ETI-URGENCIA | 2 | Cumple | 1 | 2 |
| ETI-DISENO-ADICTIVO | 3 | No aplica (no hay contenido infinito) | — | — |
| MAN-COSTES-OCULTOS | 3 | No aplica (la reserva es gratuita) | — | — |
| MAN-CANCELACION | 3 | Cumple (el correo de confirmación permite anular) | 1 | 3 |
| MAN-IA-TRANSPARENCIA | 3 | No aplica (no hay IA) | — | — |
| **Suma** | **20** | | | **18** |

Nota(U7) = 10 × 18 / 20 = **9,00**

### Paso 2 · Índice bruto

| Dimensión | Peso | Nota | Peso × Nota |
|---|---|---|---|
| U1 | 15 | 8,888… | 133,333… |
| U2 | 15 | 9,000 | 135,000 |
| U3 | 10 | 7,714… | 77,143 |
| U4 | 10 | 4,091… | 40,909 |
| U5 | 10 | 9,286… | 92,857 |
| U7 | 10 | 9,000 | 90,000 |
| **Total** | **70** | | **569,242** |

IUX bruto = 569,242 / 70 = **8,13**

### Paso 3 · Cobertura y techos

- **Cobertura:** checks aplicables suman *w* = 82; desconocidos: PERF-INP (3) y SAT-SUS (3). Cobertura = 76 / 82 = **92,7 %**.
- **T1:** ningún *check* crítico en «no cumple» → no aplica.
- **T2:** hay un *check* crítico en «parcial» (ETI-COOKIES-RECHAZO) y uno alto en «no cumple» (FORM-OBLIGATORIOS), así que la nota no podría pasar de 8,9. Como 8,13 < 8,9, no cambia nada.

**IUX final = 8,13 → «Buena».** Los problemas que más puntos quitan están en U4 (formulario): marcar los campos obligatorios y aceptar el teléfono con espacios.

### Paso 4 · Comprobaciones de robustez

- **Sensibilidad a los pesos:** con todos los pesos iguales (10 cada dimensión), el IUX bruto sería **8,00**: sigue siendo «Buena».
- **Variante con fallo crítico:** si «Rechazar» no estuviera en la primera capa (ETI-COOKIES-RECHAZO en «no cumple»), el IUX bruto sería 7,99, pero **T1 lo limita a 4,9 → «Deficiente»**. Una web con un buen formulario no puede tapar un consentimiento inválido.

Repetir el cálculo con los mismos resultados da siempre **8,13**: no hay ningún paso que dependa del criterio de quien calcula.

## 10. Versión de la métrica y cómo cambiarla

La métrica se versiona con [SemVer](https://semver.org/lang/es/), independiente de la versión del repositorio:

| Cambio | Versión | Ejemplo |
|---|---|---|
| Pesos, dimensiones, anclas, techos o severidades | **Mayor** (2.0.0) | Subir U7 a 15. Las notas dejan de ser comparables con las anteriores |
| Añadir o quitar un *check* sin tocar lo demás | **Menor** (1.1.0) | Nuevo *check* de búsqueda interna |
| Redacción o aclaraciones sin efecto en la nota | **Parche** (1.0.1) | Mejorar el texto de una pregunta experta |

Todo cambio se anota en el [CHANGELOG](../../CHANGELOG.md) con su motivo y su fuente de 01 o 02, y se aprueba en una Pull Request.

## 11. Qué no mide esta métrica

| Fuera de la métrica | Dónde se evalúa | Por qué |
|---|---|---|
| Conformidad con WCAG (contraste, texto alternativo, teclado, ARIA, tamaño mínimo de objetivos…) | [auditor-wcag](https://github.com/Digital2DAMLaboral/auditor-wcag) | Accesibilidad técnica ([ficha 18](../01-estandares-y-referentes/fichas/18-referentes-de-frontera.md)) |
| Color, tipografía, consistencia visual de componentes | [auditor-ui](https://github.com/Digital2DAMLaboral/auditor-ui) | Diseño visual ([ficha 18](../01-estandares-y-referentes/fichas/18-referentes-de-frontera.md)) |
| Huella de carbono por visita | — | Descartado: sostenibilidad, no usabilidad ([criterio](../01-estandares-y-referentes/criterio-de-seleccion.md#tabla-de-decisión)) |
| Impacto estimado en conversión | — | Es una correlación (H6); puede mostrarse en el informe como dato orientativo, nunca en la nota |
| Madurez UX del equipo | — | Evalúa el proceso, no el producto (H9) |

**Relación con el prototipo del equipo.** El equipo ya tiene un prototipo funcional con 8 dimensiones (IUX v2). Esta métrica es su versión **solo UX**: U1–U7 corresponden a sus dimensiones D2–D8; la accesibilidad (D1) y la parte visual de D4 se derivan a los otros auditores.

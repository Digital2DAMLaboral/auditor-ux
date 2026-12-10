# 02 — SOTA (estado del arte)

Estado del arte en experiencia de usuario (UX) en 2026: qué está cambiando, qué herramientas existen para evaluarla y qué carencias tienen. Las carencias se numeran (C1, C2…) para poder trazarlas hasta la [métrica](../03-sistema-de-metrica/README.md) y el [diseño del auditor](../04-auditor-reutilizable/README.md).

**Cómo leer las fuentes.** Cada dato lleva su enlace, y todas las fuentes se consultaron el **2026-12-10** (lista completa al final). Se marca:

- **[V] verificado:** dato comprobado en la fuente primaria (norma, decisión oficial, documentación) o en el informe original.
- **[D] declarado:** dato que publica el propio fabricante sobre su herramienta y que nadie ha validado de forma independiente.

## Índice

- [1. Fuerzas que cambian la UX en 2026](#1-fuerzas-que-cambian-la-ux-en-2026)
- [2. Comparativa de herramientas](#2-comparativa-de-herramientas)
- [3. Carencias y decisiones que justifican](#3-carencias-y-decisiones-que-justifican)
- [4. Conclusión](#4-conclusión)
- [Fuentes](#fuentes)

## 1. Fuerzas que cambian la UX en 2026

### H1. La IA acelera la producción, no la evaluación: la deuda UX

- Nielsen Norman Group describe la **«era custodial» de la UX**: la IA permite generar contenido, prototipos y funcionalidades mucho más rápido, pero producir se ha vuelto más barato que evaluar. Cuando la evaluación no sigue el ritmo, se acumula **deuda UX**: el producto funciona para una demostración, pero luego aparecen confusión y pérdida de confianza. [V] ([Kaley y Budiu, NN/g, 28-08-2026](https://www.nngroup.com/articles/ai-ux-debt/))
- Evaluar con modelos de lenguaje no resuelve el problema por sí solo: en marzo de 2025, dos investigadores de Microsoft midieron cuatro herramientas de IA para análisis UX con una precisión de **entre el 50 % y el 70 %**. [V] ([Moran, NN/g, 30-01-2026](https://www.nngroup.com/articles/baymard-ai-tool-accuracy/))

**Implicación:** hace falta una evaluación **repetible y rápida**, con reglas deterministas y trazables, que pueda ejecutarse en cada iteración.

### H2. La transparencia de la IA pasa a ser obligatoria

- El **artículo 50 del Reglamento (UE) 2024/1689** obliga a diseñar los sistemas de IA que interactúan con personas para que estas sepan que hablan con una IA. Es aplicable desde el **2 de agosto de 2026**, y la Comisión publicó el **20 de julio de 2026** unas directrices no vinculantes sobre estas obligaciones. [V] ([Reglamento de IA](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) · [Comisión Europea](https://digital-strategy.ec.europa.eu/en/news/commission-publishes-guidelines-transparency-obligations-providers-and-deployers-certain-ai-systems))
- Las guías de diseño de referencia siguen siendo las **18 pautas de interacción persona-IA** de Microsoft (CHI 2019). [V] ([Microsoft Research](https://www.microsoft.com/en-us/research/project/guidelines-for-human-ai-interaction/))

### H3. Los patrones engañosos son frecuentes

- En el barrido de la Comisión Europea y la red CPC sobre **399 tiendas online**, **148** usaban al menos uno de tres patrones: **42** con cuentas atrás falsas, **54** que dirigían hacia ciertas opciones con el diseño o el lenguaje y **70** que ocultaban información importante. [V] ([Comisión Europea, IP/23/418, 30-01-2023](https://ec.europa.eu/commission/presscorner/detail/en/ip_23_418))

### H4. El DSA ya se aplica contra el diseño engañoso y adictivo

- **05-12-2025:** primera decisión de incumplimiento del DSA. X es multada con **120 millones de euros**, entre otros motivos por el **diseño engañoso de su marca azul** de verificación. [V] ([Comisión Europea](https://digital-strategy.ec.europa.eu/en/news/commission-fines-x-eu120-million-under-digital-services-act))
- **06-02-2026:** conclusión preliminar de que el **diseño adictivo de TikTok** infringe el DSA: scroll infinito, reproducción automática, notificaciones push y recomendaciones muy personalizadas. [V] ([Comisión Europea](https://digital-strategy.ec.europa.eu/en/news/commission-preliminarily-finds-tiktoks-addictive-design-breach-digital-services-act))
- **10-07-2026:** conclusión preliminar sobre el **diseño adictivo de Instagram y Facebook**: recomendaciones muy personalizadas, reproducción automática y scroll infinito. [V] ([Comisión Europea](https://digital-strategy.ec.europa.eu/en/news/commission-preliminarily-finds-addictive-design-instagram-and-facebook-breach-digital-services-act))

### H5. El consentimiento de cookies tiene reglas de diseño concretas

- La **Guía sobre el uso de las cookies de la AEPD** (actualizada en julio de 2023, exigible desde el 11 de enero de 2024) obliga a ofrecer **«Rechazar» en la primera capa**, en un lugar y formato destacados y **al mismo nivel que «Aceptar»**. [V] ([AEPD, nota de prensa](https://www.aepd.es/prensa-y-comunicacion/notas-de-prensa/aepd-actualiza-guia-cookies-para-adaptarla-a-nuevas-directrices-cepd) · [guía](https://aepd.es/sites/default/files/2020-07/guia-cookies.pdf))

### H6. El rendimiento percibido tiene umbrales públicos y efecto en negocio

- Los Core Web Vitals fijan «bueno» y «deficiente»: **LCP ≤ 2,5 s / > 4 s**, **INP ≤ 200 ms / > 500 ms**, **CLS ≤ 0,1 / > 0,25**. [V] ([web.dev](https://web.dev/articles/defining-core-web-vitals-thresholds))
- Shopify publicó el 27-04-2026 un análisis de sus tiendas: la conversión tiende a ser **un 3,5 % menor por cada 100 ms más** de carga. La propia fuente aclara que es **correlación, no causalidad**. [V] ([Krzeszowiak, Shopify](https://www.shopify.com/enterprise/blog/store-speed-conversion))

### H7. Llegan las auditorías UX con IA, con precisión declarada

- **Baymard UX-Ray** analiza webs de comercio electrónico en **209 parámetros de UX** desde el 1 de febrero de 2026 (39 en octubre de 2025). [V] ([Baymard, 05-02-2026](https://baymard.com/blog/ux-ray-progress-2026))
- Baymard afirma una **precisión del 95 %** frente a expertos humanos, y solo incluye las directrices en las que alcanza ese umbral. [D] ([Baymard](https://baymard.com/blog/ai-heuristic-evaluations))

### H8. La automatización tiene límites conocidos

La mejor evidencia viene del área vecina de accesibilidad (que en esta familia evalúa [auditor-wcag](https://github.com/Digital2DAMLaboral/auditor-wcag)), pero la lección vale para UX: una parte de los problemas exige juicio humano.

- El Government Digital Service británico probó **10 herramientas automáticas** sobre una página llena de barreras: el **29 %** de las barreras no lo detectó **ninguna**. [V] ([GDS, 24-02-2017](https://accessibility.blog.gov.uk/2017/02/24/what-we-found-when-we-tested-tools-on-the-worlds-least-accessible-webpage/))
- Deque, midiendo por **volumen de incidencias** en más de 13.000 páginas, sitúa en el **57 %** lo que detectan sus pruebas automáticas. [D] ([Deque, 10-03-2021](https://www.deque.com/blog/automated-testing-study-identifies-57-percent-of-digital-accessibility-issues/))

### H9. De auditar productos a evaluar la madurez del proceso

- En junio de 2026 se publicó **ISO 9241-222:2026**, una autoevaluación del enfoque de diseño centrado en las personas de una organización. [V] ([ISO](https://www.iso.org/standard/88373.html))

## 2. Comparativa de herramientas

| Herramienta | Tipo | Qué mide | Cómo puntúa | Límite para auditar UX |
|---|---|---|---|---|
| [Lighthouse](https://developer.chrome.com/docs/lighthouse/accessibility/scoring) | Automática | Rendimiento, accesibilidad, buenas prácticas, SEO | 0–100 por categoría; la de accesibilidad es una media ponderada de auditorías que pasan o fallan, con pesos de axe | No evalúa usabilidad, contenido ni patrones engañosos |
| [axe-core](https://github.com/dequelabs/axe-core) | Automática | Accesibilidad WCAG | Lista de incidencias por impacto | Área de auditor-wcag; no juzga usabilidad |
| [Baymard UX-Ray](https://baymard.com/blog/ux-ray-progress-2026) | Automática con IA | 209 parámetros de UX de comercio electrónico | Resultado frente a sus directrices | Solo comercio electrónico; precisión declarada [D]; no cubre consentimiento ni DSA |
| Evaluación heurística ([ficha 02](../01-estandares-y-referentes/fichas/02-nielsen-severidad.md)) | Experta | Usabilidad frente a heurísticas | Severidad 0–4 por problema | Lenta y depende del evaluador: hacen falta 3–5 personas |
| SUS ([ficha 16](../01-estandares-y-referentes/fichas/16-instrumentos-de-percepcion.md)) | Con usuarios | Usabilidad percibida | 0–100 | Necesita usuarios reales; no dice qué corregir |
| Analítica y pruebas remotas ([Maze](https://maze.co/), [Hotjar](https://www.hotjar.com/), [UserTesting](https://www.usertesting.com/)) | Comportamiento real | Tareas, clics, grabaciones | Métricas de tarea | Producto en producción; la analítica exige consentimiento |
| [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Base de conocimiento para agentes de IA | Recomienda estilos y reglas UX al generar interfaces | No puntúa | Sirve para generar, no para auditar |

> Las celdas de «Qué mide» y «Cómo puntúa» se basan en la documentación enlazada en cada fila. «Límite para auditar UX» es la valoración del equipo frente al alcance de este auditor.

## 3. Carencias y decisiones que justifican

| # | Carencia | Evidencia | Decisión posterior |
|---|---|---|---|
| C1 | Ninguna herramienta de la tabla comprueba patrones engañosos ni el diseño del consentimiento | H3, H4, H5 | Dimensión **U7 Ética** con *checks* de cookies, casillas premarcadas, culpabilización, urgencia falsa, costes ocultos y baja ([03](../03-sistema-de-metrica/README.md#u7-ética-privacidad-y-patrones-engañosos)) |
| C2 | El diseño adictivo es el centro de las actuaciones del DSA y nadie lo audita | H4 | *Check* **ETI-DISENO-ADICTIVO** (scroll infinito sin pie alcanzable, reproducción automática, notificaciones push al cargar) |
| C3 | La transparencia de la IA es obligatoria, pero no se comprueba | H2 | Pregunta experta **MAN-IA-TRANSPARENCIA** |
| C4 | Lo que no se puede automatizar se ignora | H1, H8 | **Cuestionario experto** basado en heurísticas, **cobertura** visible en el informe y regla **`unknown` no penaliza** |
| C5 | Una nota alta puede ocultar un problema grave | H8 | **Techos de nota**: un fallo crítico limita la nota a 4,9, y «Excelente» exige la evaluación completa |
| C6 | Cada herramienta usa su escala y miran cosas distintas | Tabla del apartado 2 | **Índice único de 0 a 10** por dimensiones, con la referencia y la corrección de cada fallo |
| C7 | La precisión de las herramientas con IA no está validada o es baja | H1, H7 | **Reglas deterministas**: misma web, misma versión → misma nota; cada punto perdido apunta a una regla y a su evidencia |
| C8 | La evaluación no sigue el ritmo de la producción con IA | H1 | Auditor **ejecutable en cada iteración** y en integración continua, con histórico ([04](../04-auditor-reutilizable/requisitos-analisis.md)) |
| C9 | El rendimiento se mide en milisegundos, sin lectura de experiencia | H6 | Dimensión **U2 Rendimiento percibido** con los umbrales de Core Web Vitals. La lectura de negocio queda **fuera de la nota** (es correlación) |
| C10 | Las herramientas evalúan productos, no la madurez del equipo | H9 | **Fuera del alcance** de la nota; se anota como línea futura |

## 4. Conclusión

Las herramientas actuales son útiles pero están **aisladas**: las automáticas son rápidas y no ven el contexto, la evaluación experta es profunda y lenta, y los cuestionarios con usuarios no dicen qué corregir. A la vez, la presión regulatoria (DSA, AEPD, Reglamento de IA) y la producción acelerada por IA piden una evaluación **continua, trazable y reproducible**.

De ahí salen las tres ideas que guían las fases siguientes:

1. **Un índice único y explicable** que combine *checks* automáticos y preguntas expertas (C4, C6).
2. **Ética y transparencia como parte de la UX**, no como un añadido legal (C1, C2, C3).
3. **Honestidad sobre lo que no se mide**: lo desconocido no penaliza, pero se declara y limita la nota máxima (C4, C5, C7).

## Fuentes

Todas consultadas el **2026-12-10**.

| Fuente | Organismo | Tipo |
|---|---|---|
| [The Custodial Era of UX: Cleaning Up After AI](https://www.nngroup.com/articles/ai-ux-debt/) | Nielsen Norman Group (28-08-2026) | Artículo de investigación aplicada |
| [Demand Accuracy in Your AI Tools: Lessons from Baymard Institute](https://www.nngroup.com/articles/baymard-ai-tool-accuracy/) | Nielsen Norman Group (30-01-2026) | Artículo |
| [Reglamento (UE) 2024/1689 (Reglamento de IA)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) | Unión Europea | Ley |
| [Guidelines on transparency obligations (art. 50)](https://digital-strategy.ec.europa.eu/en/news/commission-publishes-guidelines-transparency-obligations-providers-and-deployers-certain-ai-systems) | Comisión Europea (20-07-2026) | Directrices no vinculantes |
| [Guidelines for Human-AI Interaction](https://www.microsoft.com/en-us/research/project/guidelines-for-human-ai-interaction/) | Microsoft Research (CHI 2019) | Guía de diseño |
| [Consumer protection: manipulative online practices found on 148 out of 399 online shops screened](https://ec.europa.eu/commission/presscorner/detail/en/ip_23_418) | Comisión Europea (IP/23/418, 30-01-2023) | Nota de prensa oficial |
| [Commission fines X €120 million under the Digital Services Act](https://digital-strategy.ec.europa.eu/en/news/commission-fines-x-eu120-million-under-digital-services-act) | Comisión Europea (05-12-2025) | Decisión |
| [Commission preliminarily finds TikTok's addictive design in breach of the DSA](https://digital-strategy.ec.europa.eu/en/news/commission-preliminarily-finds-tiktoks-addictive-design-breach-digital-services-act) | Comisión Europea (06-02-2026) | Conclusiones preliminares |
| [Commission preliminarily finds the addictive design of Instagram and Facebook in breach of the DSA](https://digital-strategy.ec.europa.eu/en/news/commission-preliminarily-finds-addictive-design-instagram-and-facebook-breach-digital-services-act) | Comisión Europea (10-07-2026) | Conclusiones preliminares |
| [La AEPD actualiza su Guía sobre el uso de cookies](https://www.aepd.es/prensa-y-comunicacion/notas-de-prensa/aepd-actualiza-guia-cookies-para-adaptarla-a-nuevas-directrices-cepd) · [Guía sobre el uso de las cookies](https://aepd.es/sites/default/files/2020-07/guia-cookies.pdf) | AEPD (julio de 2023) | Guía de la autoridad de control |
| [How the Core Web Vitals metrics thresholds were defined](https://web.dev/articles/defining-core-web-vitals-thresholds) | Google (actualizado el 07-05-2025) | Documentación técnica |
| [Store Speed and Conversion: What the Data Shows](https://www.shopify.com/enterprise/blog/store-speed-conversion) | Shopify (27-04-2026) | Análisis de datos del proveedor |
| [2026 Progress: Instant UX Analysis Across 209 UX Parameters](https://baymard.com/blog/ux-ray-progress-2026) · [AI Heuristic UX Evaluations with a 95% Accuracy Rate](https://baymard.com/blog/ai-heuristic-evaluations) | Baymard Institute (2026) | Publicación del fabricante |
| [What we found when we tested tools on the world's least-accessible webpage](https://accessibility.blog.gov.uk/2017/02/24/what-we-found-when-we-tested-tools-on-the-worlds-least-accessible-webpage/) | Government Digital Service (24-02-2017) | Experimento publicado |
| [Automated Testing Study Identifies 57 Percent of Digital Accessibility Issues](https://www.deque.com/blog/automated-testing-study-identifies-57-percent-of-digital-accessibility-issues/) | Deque Systems (10-03-2021) | Estudio del fabricante |
| [ISO 9241-222:2026](https://www.iso.org/standard/88373.html) | ISO (junio de 2026) | Norma |
| [Lighthouse accessibility score](https://developer.chrome.com/docs/lighthouse/accessibility/scoring) | Google | Documentación técnica |

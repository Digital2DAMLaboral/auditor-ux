# Ficha — Core Web Vitals (rendimiento percibido)

| Campo | Valor |
|---|---|
| Tipo | Métrica / guía técnica |
| Organismo | Google (web.dev, Chrome) |
| Versión vigente | LCP, INP y CLS (INP sustituyó a FID en 2024); artículo de umbrales actualizado el 7 de mayo de 2025 |
| Fuente primaria | https://web.dev/articles/defining-core-web-vitals-thresholds · https://developers.google.com/search/docs/appearance/core-web-vitals |
| Fecha de consulta | 2026-12-10 |
| Decisión | **USAR** |

## Qué exige o propone

Tres métricas de la **experiencia real** de carga e interacción, cada una con un umbral de «bueno» y otro de «deficiente», medidos sobre el percentil 75 de las visitas:

| Métrica | Qué mide | Bueno | Deficiente |
|---|---|---|---|
| **LCP** (Largest Contentful Paint) | Velocidad de carga percibida: cuándo aparece el contenido principal | ≤ 2,5 s | > 4,0 s |
| **INP** (Interaction to Next Paint) | Capacidad de respuesta a la interacción | ≤ 200 ms | > 500 ms |
| **CLS** (Cumulative Layout Shift) | Estabilidad visual: saltos inesperados del contenido | ≤ 0,1 | > 0,25 |

Google explica que el objetivo de los umbrales es que las páginas que los cumplen ofrezcan una experiencia de calidad, y que se eligieron además para que fueran alcanzables por una parte suficiente de la web.

## A quién aplica

A cualquier página web. Se mide con datos de campo (usuarios reales) o, de forma aproximada, en laboratorio.

## Qué parte es medible

- LCP y CLS se miden en laboratorio con un navegador automatizado.
- INP necesita interacciones; si el auditor no puede provocarlas de forma fiable, el resultado es **desconocido** (no penaliza).

## Relación con la métrica (Fase 03)

Fundamenta la dimensión de **rendimiento percibido** y sus umbrales. Complementa el umbral de Doherty (respuesta percibida por debajo de unos 400 ms) recogido en [Laws of UX](11-laws-of-ux.md).

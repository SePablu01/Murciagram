# MurciaGram - El Pinterest de la Región de Murcia

Plataforma web de inspiración visual desarrollada para promocionar el patrimonio histórico, natural y gastronómico de los municipios de la Región de Murcia.

## Características Técnicas Implementadas

- **HTML5 Semántico y SEO:** Maquetación estructurada exclusivamente con etiquetas semánticas (`<header>`, `<nav>`, `<main>`, `<aside>`, `<article>`, `<figure>`, `<figcaption>`, `<footer>`), metaetiquetas `viewport`, indexación y Open Graph.
- **CSS3 Mobile-First & Range Syntax:** Diseño base optimizado para móviles (`< 600px`) escalando hacia tableta (`(width >= 600px) and (width <= 800px)`) y escritorio (`(width > 800px)`) mediante sintaxis matemática moderna, CSS Grid y Flexbox.
- **Microinteracciones UI/UX:** Tarjetas con transiciones basadas en curvas `cubic-bezier`, efecto hover estilo Pinterest con overlay informativo, botones de acción y estado permanente mediante `:checked`.
- **Optimización de Rendimiento:** Uso de `<picture>` con `source` condicional por ancho de pantalla y carga diferida nativa (`loading="lazy"`).
- **Hoja de Estilos de Impresión:** Reglas `@media print` para optimizar la lectura en papel ocultando elementos interactivos.

## Automatización de Imágenes con ImageMagick

El proyecto incluye una tarea configurada en `.vscode/tasks.json` que procesa por lotes todas las imágenes ubicadas en `/assets/raw` y genera automáticamente en `/assets/img` dos versiones optimizadas:
- Versión móvil (`*-mobile.jpg`): escalada a `400px` de ancho.
- Versión escritorio (`*-desktop.jpg`): escalada a `1000px` de ancho.

Para ejecutarla desde Visual Studio Code: `Terminal > Ejecutar tarea de compilación` (`Ctrl + Shift + B`).

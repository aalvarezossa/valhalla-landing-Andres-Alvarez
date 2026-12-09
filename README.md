# Valhalla — Landing Page

Landing page responsiva y accesible para **Valhalla**, startup de Medellín dedicada a auditar la calidad y seguridad del software de pymes latinoamericanas. Construida con HTML5 semántico, CSS vanilla *mobile-first* sin JavaScript y una sección de precios desarrollada con Tailwind CSS v3 desde CDN.

## Información del autor

- **Nombre completo:** Andrés Felipe Álvarez Ossa
- **Clan:** Nakamoto
- **Cohorte:** Cohorte 8
- **Programa:** Desarrollo de Software — Riwi

## Enlaces del proyecto

- **Repositorio en GitHub:** `https://github.com/aalvarezossa/valhalla-landing-Andres-Alvarez.git`
- **Sitio publicado en GitHub Pages:** `https://aalvarezossa.github.io/valhalla-landing-Andres-Alvarez/`

## Evidencias visuales y validación W3C

### Vista móvil (375 px)
![Vista móvil 375px-1](assets/img/screenshot-mobile-375/1.png)
![Vista móvil 375px-2](assets/img/screenshot-mobile-375/2.png)
![Vista móvil 375px-3](assets/img/screenshot-mobile-375/3.png)
![Vista móvil 375px-4](assets/img/screenshot-mobile-375/4.png)
![Vista móvil 375px-5](assets/img/screenshot-mobile-375/5.png)
![Vista móvil 375px-6](assets/img/screenshot-mobile-375/6.png)
![Vista móvil 375px-7](assets/img/screenshot-mobile-375/7.png)

### Vista escritorio (1440 px)
![Vista escritorio 1440px-1](assets/img/screenshot-desktop-1440/1.png)
![Vista escritorio 1440px-2](assets/img/screenshot-desktop-1440/2.png)
![Vista escritorio 1440px-3](assets/img/screenshot-desktop-1440/3.png)
![Vista escritorio 1440px-4](assets/img/screenshot-desktop-1440/4.png)

### Validación HTML5 en W3C Validator
![Validación W3C](assets/img/w3c-validator.png)

## Decisiones técnicas

1. **Uso de etiquetas semánticas (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<details>`, `<footer>`):**
   Elegí etiquetas semánticas en lugar de contenedores `<div>` genéricos para darle significado estructural real a cada bloque de la landing. Esto mejora la accesibilidad para lectores de pantalla, facilita la navegación por teclado mediante hitos (`landmarks`) y permite que el documento pase la validación W3C con una jerarquía clara de encabezados (`h1` único en el hero y `h2` por cada sección).

2. **Menú móvil y selección de testimonios sin JavaScript:**
   - **Menú móvil:** Se implementó mediante un `<input type="checkbox">` oculto visualmente (`nav-toggle`) asociado a un `<label>` accesible y al selector general de hermanos (`~ .site-nav`) en CSS. Al activarse en pantallas pequeñas, despliega el menú vertical sin requerir scripts.
   - **Testimonios:** En lugar de flechas con lógica JS, se utilizaron enlaces de ancla (`#testimonial-1`, `#testimonial-2`, `#testimonial-3`) conectados con los `id` de cada tarjeta y la pseudoclase `:target` en CSS para resaltar el testimonio seleccionado manteniendo `scroll-margin-top` para que el encabezado fijo no lo tape.

3. **Combinación de CSS Grid y Flexbox en la maquetación:**
   Utilicé **CSS Grid** para las estructuras bidimensionales o de columnas adaptables (como las secciones *Nosotros*, *Cómo funciona*, *Preguntas frecuentes* y la pista de *Testimonios*, pasando de `1fr` en móvil a `2` o `3` columnas en escritorio) y **Flexbox** para alineaciones lineales de componentes internos (barra de navegación, formularios tipo píldora, encabezados de tarjetas y pie de página).

## Extras realizados (Plus)

- **Plus A — Framework CSS por CDN (`#pricing`):**
  Elegí **Tailwind CSS v3 (`3.4.17`)** desde su CDN oficial porque permite configurar los tokens exactos de color y tipografía de Valhalla mediante `tailwind.config` (`theme.extend`) y desactivar `preflight` (`corePlugins: { preflight: false }`). De ese modo pude construir la rejilla responsiva de los 3 planes (*Básico*, *Pro* y *Empresa*) únicamente con clases utilitarias sin alterar los estilos del CSS vanilla del resto de la página.
- **Plus B — Uso responsable de IA:**
  Documentado en el archivo [`PROMPTS.md`](./PROMPTS.md).

## Declaración de uso de IA

- **¿Se utilizó IA?:** Sí, como asistente técnico puntual durante el desarrollo.
- **¿En qué se utilizó?:** Apoyo en la estructuración incremental paso a paso del código HTML5/CSS, verificación de reglas de accesibilidad/responsive sin JavaScript, configuración aislada de Tailwind CSS v3 (`preflight: false`) para la sección de precios y redacción estructurada de la documentación.
- **¿Dónde está documentado?:** En el archivo [`PROMPTS.md`](./PROMPTS.md) ubicado en la raíz del repositorio.

## Retos encontrados y cómo se resolvieron

1. **Evitar que Tailwind CSS alterara los estilos base de CSS vanilla:**
   Al cargar Tailwind v3 por CDN, su hoja de reinicio (*Preflight*) modifica márgenes y estilos por defecto de encabezados y listas. Se resolvió configurando `corePlugins: { preflight: false }` dentro de `tailwind.config`, aislando las utilidades de Tailwind exclusivamente en `#pricing`.
2. **Mantener el enfoque *mobile-first* desde `320 px` sin desbordamiento horizontal:**
   En anchos estrechos como `320 px` y `375 px`, los formularios en fila y los encabezados grandes podían generar desplazamiento lateral. Se resolvió usando `clamp()` para tipografías fluidas, formularios apilados en columna en móvil que pasan a fila desde `768 px` y `overflow-x: clip` en `body`.
3. **Gestión limpia de ramas en Git durante el desarrollo incremental:**
   Al cambiar entre ramas sin confirmar cambios locales en `css/styles.css`, se detectó un archivo vacío antes de hacer commit. Se resolvió verificando el historial con `git log` y `git status`, restaurando el archivo completo en la rama de trabajo y asegurando siempre un commit limpio antes de cada `git switch` y Pull Request hacia `main`.
# Registro de uso responsable de IA — Valhalla Landing Page

Este documento registra los prompts utilizados como apoyo puntual durante el desarrollo de la prueba técnica **Valhalla**, detallando el objetivo, la técnica de prompting aplicada, el resultado obtenido y las decisiones tomadas sobre cada respuesta.

---

## Prompt 1: Estructura base HTML5 semántica y tokens CSS

- **Objetivo:** Definir el esqueleto inicial de `index.html` y las variables CSS obligatorias del sistema de diseño sin utilizar JavaScript ni frameworks en el núcleo.
- **Prompt exacto:**
  > "Actúa como desarrollador frontend senior. Genera el esqueleto base en HTML5 semántico y CSS vanilla para la landing page de Valhalla usando exclusivamente estos tokens: fondo #0D121C, tarjetas #1C2333, footer #1E293B, acento #D6F98A, texto #FFFFFF, texto secundario #8A93A6, error #FF6B6B, tipografía Inter (400, 500, 600, 700), radio píldora 999px y radio tarjeta 24px. Restricciones: cero JavaScript, enfoque mobile-first desde 320px y nombres de clases e IDs en inglés."
- **Técnica aplicada:** Rol + Contexto + Tarea + Restricciones explícitas + Formato de salida.
- **Resumen de lo que respondió la IA:** Entregó la estructura base con `<header>`, `<main>`, `<section>` y `<footer>`, junto con el bloque `:root` en `css/styles.css` y las reglas iniciales de tipografía y cajas.
- **Qué conservé o cambié y por qué:** Conservé todos los tokens en `:root` y las etiquetas semánticas; ajusté los `id` de las secciones (`#home`, `#about`, `#services`, `#faq`, `#testimonials`, `#pricing`) para asegurar que coincidieran exactamente con los enlaces internos exigidos por el enunciado.

---

## Prompt 2: Menú móvil y navegación de testimonios sin JavaScript

- **Objetivo:** Resolver la interacción del menú hamburguesa en móvil y los 3 indicadores circulares de testimonios usando únicamente HTML y CSS.
- **Prompt exacto:**
  > "Como especialista en CSS accesible, muéstrame cómo implementar en HTML y CSS puro: 1) un menú móvil desplegable con checkbox y label accesible que pase a barra horizontal desde 768px, y 2) tres indicadores circulares enlazados a #testimonial-1, #testimonial-2 y #testimonial-3 que resalten la tarjeta activa con :target sin quedar ocultas detrás de un header sticky."
- **Técnica aplicada:** Rol + Tarea dividida en dos requisitos + Restricciones técnicas (sin JS, accesibilidad con teclado).
- **Resumen de lo que respondió la IA:** Propuso el patrón `input[type="checkbox"]:checked ~ .site-nav` con estilos `:focus-visible`, y para testimonios propuso enlaces de ancla con `scroll-margin-top` y `:target`.
- **Qué conservé o cambié y por qué:** Conservé ambos mecanismos porque cumplen al 100% con la regla de cero JavaScript y son navegables con teclado. Añadí áreas táctiles mínimas de `44px × 44px` en los botones indicadores y en el botón del menú móvil para mejorar la usabilidad en pantallas de `320px` y `375px`.

---

## Prompt 3: Sección de precios (`#pricing`) aislada con Tailwind CSS v3 por CDN

- **Objetivo:** Construir la sección opcional de precios (Plus A) con Tailwind CSS v3 sin afectar los estilos vanilla del resto del sitio.
- **Prompt exacto:**
  > "Construye únicamente la sección #pricing de Valhalla usando clases de Tailwind CSS v3 (CDN 3.4.17). Incluye el bloque tailwind.config con los colores del sistema de diseño en theme.extend y desactiva preflight para no romper mi CSS vanilla. Incluye 3 planes: Básico (40 USD por repositorio al mes), Pro (70 USD, destacado) y Empresa (110 USD), cada uno con 3 beneficios y un botón hacia #faq."
- **Técnica aplicada:** Contexto + Restricciones de aislamiento (`preflight: false`, versión fija `3.4.17`) + Especificación exacta de datos.
- **Resumen de lo que respondió la IA:** Generó el `<script>` de CDN, la configuración `tailwind.config` con `corePlugins: { preflight: false }` y una rejilla responsiva (`grid-cols-1 md:grid-cols-2 lg:grid-cols-3`) con los tres planes.
- **Qué conservé o cambié y por qué:** Conservé la configuración de `preflight: false` y las clases utilitarias responsivas (`sm:`, `md:`, `lg:`, `hover:`, `focus-visible:`). Revisé que los enlaces de cada plan apuntaran directamente a `#faq` y que los textos de beneficios reflejaran los servicios reales de auditoría de Valhalla.

---

## Prompt 4: Auditoría de accesibilidad, contraste y validación W3C

- **Objetivo:** Revisar el HTML y CSS completos para corregir posibles problemas de accesibilidad, navegación por teclado y estándares W3C antes de publicar en GitHub Pages.
- **Prompt exacto:**
  > "Revisa mi código HTML y CSS de la landing page de Valhalla como auditor de accesibilidad web (WCAG AA) y validador W3C. Verifica jerarquía de encabezados, etiquetas de formularios, estados :focus-visible, enlaces vacíos, soporte para prefers-reduced-motion y ausencia de desbordamiento horizontal en 320px."
- **Técnica aplicada:** Rol de auditor + Lista de verificación técnica + Restricciones de cumplimiento.
- **Resumen de lo que respondió la IA:** Sugirió añadir un enlace `skip-link` para saltar al contenido principal, etiquetas `<label class="visually-hidden">` asociadas a los campos de correo, `scroll-padding-top` en `html` y la media query `@media (prefers-reduced-motion: reduce)`.
- **Qué conservé o cambié y por qué:** Incorporé todas las mejoras propuestas porque fortalecen la navegación con teclado y la validación W3C sin agregar complejidad innecesaria.

---

## Reflexión final: ¿En qué momento la IA dio algo incorrecto o incompleto y cómo lo detecté?

Durante el desarrollo detecté dos situaciones en las que fue necesario intervenir y corregir la salida de la IA:

1. **Separación de etiquetas `<script>` con Tailwind CSS v3 por CDN:** Al integrar Tailwind CSS v3, el enunciado indica que no se permiten etiquetas `<script>`, salvo el CDN de Tailwind y su bloque de configuración. Inicialmente tuve que verificar con cuidado que no se introdujera ningún script adicional ni interactividad JS en el menú o en los testimonios, revisando línea por línea el `<head>` y el final del `<body>` para confirmar que solo existieran la carga del CDN (`3.4.17`) y el objeto `tailwind.config`.
2. **Rutas de imágenes y manejo de ramas en Git:** En una de las iteraciones iniciales, al cambiar de rama sin haber ejecutado `git commit` previo sobre `css/styles.css`, el archivo quedó vacío en mi entorno local. Lo detecté al recargar la vista previa en el navegador y comprobar que se habían perdido los estilos; lo solucioné revisando `git status` y `git log`, restaurando la hoja de estilos completa y confirmando cada cambio con commits convencionales antes de cambiar de rama.
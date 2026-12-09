# Registro de consultas y apoyo con IA

Durante el desarrollo de la landing page de **Valhalla** utilicé apoyo puntual de **Gemini** para destrabar dudas de maquetación, accesibilidad, estilos con Tailwind CSS v3 y organización del código, revisando y probando cada cambio en el navegador antes de dejarlo en el repositorio.

## Consulta 1 — Estructura base, navegación y ancla superior (#home)
- **Objetivo:** Definir la estructura semántica de `index.html`, la navegación sin JavaScript y el comportamiento correcto de `#home` al volver arriba.
- **Técnica aplicada:** Descomposición por secciones y verificación de comportamiento de anclas y scroll.
- **Prompt:**
  > "Ayúdame a armar la estructura base en HTML5 semántico y CSS vanilla para la landing page de Valhalla usando los tokens del documento (#0D121C, #1C2333, #1E293B, #D6F98A, #FFFFFF, #8A93A6, #FF6B6B y tipografía Inter), con enfoque mobile-first desde 320 px y sin JavaScript propio."
- **Respuesta:** Se propuso la estructura con `header`, `nav`, `main`, `section` y `footer`, el menú móvil con `input[type="checkbox"]` sin JS, el enlace de salto al contenido principal y los identificadores de sección.
- **Qué conservé y qué cambié:** Conservé la estructura semántica, el menú sin JavaScript y los tokens de color/tipografía. Cambié los textos de ejemplo por los oficiales en español del documento, mantuve los enlaces correspondientes a las secciones pedidas más `Precios` y moví `id="home"` al elemento superior antes del encabezado pegajoso porque tenerlo en el `<header sticky>` impedía que el scroll subiera hasta el inicio real de la página.
- **Prueba realizada:** Abrí la página en el navegador, revisé la jerarquía de encabezados, comprobé que no hubiera enlaces vacíos y probé el salto a `#home` desde el menú, el logo y el pie de página.

## Consulta 2 — Variables CSS, diseño adaptable, fondo del hero y Tailwind v3
- **Objetivo:** Organizar los tokens CSS, el diseño responsive con Grid/Flexbox, el estilo del fondo del hero y la sección de precios con Tailwind CSS v3.
- **Técnica aplicada:** Restricción de contexto y aislamiento de estilos de framework.
- **Prompt:**
  > "Muéstrame cómo organizar las variables CSS y el diseño adaptable con Grid y Flexbox para la landing de Valhalla, incluyendo el bloque de precios con Tailwind CSS v3 por CDN sin que altere el resto de estilos."
- **Respuesta:** Se estructuraron las variables en `:root`, los estilos de `:focus-visible`, las cuadrículas responsive y la carga de Tailwind v3 (`3.4.17`) con `corePlugins: { preflight: false }` y extensión de colores/fuente en `tailwind.config`.
- **Qué conservé y qué cambié:** Conservé las variables CSS, la configuración de `preflight: false` para no pisar los estilos base y la grilla adaptable. Ajusté la dirección y el difuminado de las líneas diagonales en el hero porque inicialmente cubrían todo el ancho o iban en sentido opuesto a la referencia, y revisé los espaciados en `320 px` y `375 px` para evitar desbordes horizontales.
- **Prueba realizada:** Probé la vista en `320 px`, `375 px`, `768 px` y `1440 px`, revisé `prefers-reduced-motion` y confirmé que no se generara scroll horizontal.

## Consulta 3 — Acordeón FAQ, testimonios, validación W3C y documentación
- **Objetivo:** Resolver el acordeón de preguntas frecuentes y los indicadores de testimonios sin JavaScript, y preparar la validación HTML y la documentación.
- **Técnica aplicada:** Soluciones nativas HTML/CSS y lista de verificación previa a la entrega.
- **Prompt:**
  > "Revise cómo resolver las preguntas frecuentes con details y summary, los indicadores de testimonios con anclas sin JavaScript y qué revisar en la validación HTML del W3C y en el README antes de publicar."
- **Respuesta:** Se planteó el uso de `<details>` y `<summary>` para el acordeón, enlaces `#testimonial-1`, `#testimonial-2` y `#testimonial-3` con `:target` y `scroll-margin-top`, y el flujo para validar el HTML en W3C y documentar capturas y decisiones en `README.md`.
- **Qué conservé y qué cambié:** Conservé el acordeón nativo sin JavaScript, los anclajes de testimonios y la estructura de evidencias. Corregí la sintaxis de múltiples capturas en Markdown (separando cada imagen en su propio `![alt](ruta)`) y vinculé las rutas reales guardadas en `assets/img/` y `assets/icons/` tras comprobarlas en el navegador.
- **Prueba realizada:** Probé los formularios de correo (vacío, formato inválido y válido), abrí y cerré las preguntas frecuentes, probé los enlaces de testimonios y revisé el marcado en el validador de HTML del W3C.

## Reflexión final sobre errores e imprecisiones detectadas
El apoyo de IA agilizó la resolución de dudas puntuales y la redacción inicial de bloques repetitivos, pero no sustituyó la revisión manual ni las pruebas en el navegador. Durante el proceso detecté imprecisiones que tuve que corregir por mi cuenta: diferencias entre los textos de ejemplo en inglés de la imagen de referencia y los textos oficiales en español del documento, un primer ajuste del fondo diagonal que no coincidía del todo con la dirección y el difuminado buscados, el comportamiento incompleto del ancla `#home` mientras estaba en el encabezado pegajoso, y errores de formato al intentar poner varias rutas en una sola imagen de Markdown. Validar cada cambio en el navegador, en distintos anchos de pantalla y con el validador del W3C fue clave para dejar una entrega coherente y funcional.
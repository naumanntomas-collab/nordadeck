# Guía para publicar un artículo en el blog

Nordadeck × 4Deck publica el blog como HTML estático. Cada artículo es un archivo propio. No hay generador en el repositorio: se copia la plantilla, se rellena y se registra en tres sitios.

## 1. Crear el archivo

1. Copia `blog/_plantilla.html` a `blog/mi-articulo.html`.
2. El nombre del archivo es el slug, en minúsculas y con guiones. La URL pública es `https://www.nordadeck.com/blog/mi-articulo` (sin `.html`). Vercel redirige `/blog/mi-articulo.html` a la URL limpia.
3. Sustituye todos los textos marcados con `TODO`.
4. Deja `<meta name="robots" content="noindex">` solo en la plantilla. En el artículo publicado tiene que ser `index, follow`.

Un artículo de zona (Barcelona, Mallorca, etc.) vive en la raíz, por ejemplo `teca-sintetica-mallorca.html`, y se enlaza desde el blog. No crees una segunda URL con el mismo tema.

## 2. Qué tiene que llevar cada artículo

- `<title>` único. Incluye la palabra clave y «Nordadeck × 4Deck».
- `<meta name="description">` única, con la palabra clave, en torno a 150 caracteres.
- Un solo `<h1>`. Luego `h2` y, si hace falta, `h3`.
- Unas 900–1.400 palabras útiles, más una FAQ corta.
- `link rel="canonical"` con la URL limpia: `https://www.nordadeck.com/blog/mi-articulo`.
- Open Graph: `og:title`, `og:description`, `og:url`, `og:image` (una foto que ya esté en `/fotos`).
- JSON-LD de `BlogPosting` (o `Article`) y de `FAQPage`. El de migas de pan apunta el segundo nivel a `https://www.nordadeck.com/blog`.
- Enlaces internos a artículos relacionados, a `/pe-eva`, `/resina` o `/teca-sintetica-barco`, a `/` y al presupuesto: WhatsApp `https://wa.me/34654656949` y formulario `/#contacto`.
- Imágenes solo de `/fotos`, con `alt` que describa la foto. Si la foto no dice el puerto ni el barco, el `alt` tampoco.

## 3. Registrarlo

1. En `blog/index.html`, añade una tarjeta `.blog-card` con imagen, fecha, título y una frase. El enlace usa la URL limpia.
2. En `sitemap.xml`, añade:

```xml
<url><loc>https://www.nordadeck.com/blog/mi-articulo</loc><lastmod>AAAA-MM-DD</lastmod><priority>0.6</priority></url>
```

3. `robots.txt` ya declara el sitemap. No hace falta tocarlo, salvo que la URL no deba indexarse.

`blog/_plantilla.html` está en `Disallow` y lleva `noindex`. No la enlaces ni la metas en el sitemap.

## 4. Reglas de contenido

Son estrictas. Si un dato no está ya en la web, no se escribe.

- El nombre es «Nordadeck × 4Deck».
- El servicio es «Barcelona y toda España, con oficinas en toda España», y también Italia. La sede está en Rambla de Guipúscoa 185, oficinas planta 1, Barcelona. Barcelona es la sede, nunca el límite. No escribas que solo trabajamos en Barcelona, que no hay oficina en otra ciudad, ni que el equipo «sale de Barcelona» como si el resto de España quedara fuera.
- Cifras permitidas, porque ya están en la web: más de 1500 instalaciones; más de 13 000 m²; más de 8 años; 2 años de garantía de Nordadeck; nota 5,0 en Google; presupuesto en menos de 24 horas. En producto, solo lo que dicen las fichas: PE/EVA de 6 mm, 16 colores, corte ±1 mm, vida orientativa 5–8 años según 4Deck, hasta un 40 % menos de calor que la teca natural, instalación 1–2 días; resina RX en 2–4 días, reparable, coste inicial mayor; fabricación 5–7 días hábiles; garantía limitada 4Deck de 36 meses en PE/EVA, con enlace a su política.
- No inventes precios, clientes, puertos, certificaciones ni estadísticas. En un artículo de precio por m² explica qué lo mueve (metros, forma y recorte, retirada de teca, logística, color) y pide el presupuesto. Se puede decir que agrupar cubiertas del mismo color y trabajos en el mismo puerto permite ajustar el precio.
- Una instalación concreta solo se enseña si una foto, un pie o un texto del repositorio nombra el puerto, la ciudad o el barco. Si no hay foto, dilo y pide presupuesto. La falta de foto no significa que no trabajemos en esa ciudad: el servicio sigue siendo Barcelona y toda España, con oficinas en toda España, e Italia.
- Una ficha de proyecto solo existe si la marca y el modelo se leen en la web. No adivines el modelo de una foto.
- Escribe para un armador, en español de España, sin repetir la palabra clave en cada frase.

## 5. Menú

El enlace «Blog» va en la cabecera (visible en escritorio y en móvil, clase `nav-blog` cuando el menú central se oculta) y en el pie de cada página, apuntando a `/blog`. Si creas una página nueva con el mismo diseño, copia ese enlace. No lo quites de `index.html`, `pe-eva.html` ni `resina.html`.

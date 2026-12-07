# Andersson Albarracin Cortes · Hoja de vida web

Sitio estático listo para GitHub Pages.

## Páginas
- `index.html`: página principal
- `hoja-de-vida.html`: hoja de vida
- `aula-como-taller.html`: El aula como taller
- `res-cogitans.html`: Res Cogitans (el botón «Más información» de Desafíate abre una ventana flotante con `Desafiate.mp4`)
- `desafiate.html`: página de funciones de Desafíate (HTML simple, sin React). Sus fotos están en `desafiate/`, reducidas desde los originales

## Publicar en GitHub Pages
1. Sube **todos los archivos de esta carpeta** a la raíz del repositorio (Add file → Upload files).
2. En el repositorio, ve a **Settings → Pages**.
3. En *Source* elige **Deploy from a branch**, rama `main`, carpeta `/ (root)` y guarda.
4. En uno o dos minutos el sitio queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## Notas
- Los archivos locales llevan `?v=AAAAMMDD` (index.html: `?v=20261207`). Cuando cambies un `.js` o una imagen, sube ese número en los HTML para que el navegador no muestre la versión vieja.
- En `index.html` los datos de la hoja de vida (experiencia, formación, publicaciones, etc.) están escritos directamente en el HTML, no en el JavaScript, para que Google y las redes sociales los lean. Para cambiarlos, edita el HTML.
- No escribas la etiqueta `x-dc` con su signo `<` fuera del cuerpo de la página (por ejemplo, en un comentario del `<head>`): el runtime la busca en el texto y tomaría la parte equivocada como plantilla.
- Metadatos para compartir: `assets/og-cover.jpg` (1200×630) es la imagen de vista previa. Si la cambias, sube también el `?v=` de las etiquetas `og:image` y `twitter:image`.
- `sitemap.xml`, `robots.txt`, `manifest.webmanifest` y los iconos de `assets/` forman la identidad del sitio.
- React, ReactDOM y Babel se cargan desde unpkg.com, y las fuentes desde Fontshare y Google Fonts, así que el sitio necesita internet.
- Para probarlo en tu computador usa un servidor local (por ejemplo `python -m http.server`), no abras el archivo con doble clic.

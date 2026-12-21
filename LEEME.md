# Landing: El mejor regalo de navidad

## Publicar en GitHub Pages
1. Crea un repositorio y sube todo el contenido de esta carpeta (index.html y assets/).
2. Settings > Pages > Source: "Deploy from a branch" > rama main, carpeta /root > Save.
3. En 1-2 minutos queda en https://TU-USUARIO.github.io/TU-REPO/

## Agregar fotos
1. Copia las fotos a assets/fotos/ (ideal vertical, max ~300 KB cada una).
2. En index.html busca `const FOTOS = [` y agrega:
   { src: "assets/fotos/foto1.jpg", alt: "Descripcion" },
   Con 2 o mas fotos se activa el carrusel automaticamente.

## Cambiar la frase
En index.html busca `<blockquote id="frase">` y cambia el texto.

## Vista previa en WhatsApp
En index.html reemplaza TU-USUARIO y TU-REPO en la linea og:image.

# machig0.github.io

Sitio raíz de GitHub Pages para MachiGo. La app vive en https://machig0.github.io/MACHIGO/ (repositorio MACHIG0/MACHIGO).

- `.well-known/assetlinks.json`: enlaza las apps de Android (Google Play) con la página, para que se abran sin la barra del navegador. Aquí se agregan las huellas SHA-256 de la llave de subida y de la firma de Google Play.
- `.nojekyll`: hace que GitHub Pages publique la carpeta `.well-known`.
- `index.html`: redirige a la app.

Este repositorio tiene que ser **público** y tener GitHub Pages activado (Settings → Pages → Deploy from a branch → `main` / root).

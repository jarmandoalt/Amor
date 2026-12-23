# Mi sitio

Sitio estático preparado para publicarse en GitHub Pages, sin dependencias ni proceso de compilación.

## Agregar una ruta

Cada ruta debe tener su propia carpeta y un archivo `index.html`. Por ejemplo:

```text
productos/
  index.html
```

La URL será `/productos/`. Para enlazar rutas y recursos, usa direcciones relativas para que el sitio funcione tanto en un dominio propio como bajo la ruta del repositorio en GitHub Pages:

- Desde `index.html`: `productos/` y `assets/styles.css`
- Desde `productos/index.html`: `../` y `../assets/styles.css`

La página de Rene ya está en `rene/index.html` y se publica en `/rene/`. Coloca `foto1.jpeg`, `foto3.jpeg` y `foto4.jpeg` en `rene/` para el carrusel, y `foto2.jpeg` en esa misma carpeta para la imagen final.

## Publicar en GitHub Pages

1. Sube estos archivos a la rama `main` de un repositorio en GitHub.
2. En el repositorio, abre **Settings → Pages**.
3. En **Build and deployment**, elige **GitHub Actions** como origen.
4. El workflow desplegará el sitio automáticamente en cada push a `main`. También puedes ejecutarlo manualmente desde la pestaña **Actions**.

No se requiere Node.js, instalación de paquetes ni compilación.

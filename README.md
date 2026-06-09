# Dashboard de Detecciones de Embarcaciones — MAR FUTURA

Sitio estático (un solo `index.html` con Chart.js y el logo embebidos, más la carpeta
`spectrograms/` con las imágenes). No requiere backend ni base de datos.

## Despliegue en DigitalOcean App Platform (sitio estático)

### 1. Subir el código a GitHub
Opción A — con la web de GitHub (sin instalar nada):
1. Crea un repositorio nuevo en https://github.com/new (por ej. `dashboard-marfutura`), **vacío** (sin README).
2. En esta carpeta, ejecuta:
   ```
   git remote add origin https://github.com/TU_USUARIO/dashboard-marfutura.git
   git branch -M main
   git push -u origin main
   ```

Opción B — con GitHub CLI:
   ```
   gh auth login
   gh repo create dashboard-marfutura --public --source=. --remote=origin --push
   ```

### 2. Crear la App en DigitalOcean
1. Entra a https://cloud.digitalocean.com/apps y pulsa **Create App**.
2. Elige **GitHub** como fuente y autoriza el acceso; selecciona el repo `dashboard-marfutura`, rama `main`.
3. DigitalOcean detectará un **Static Site**. Verifica:
   - **Output / Source Directory**: `/`
   - **Index Document**: `index.html`
4. Plan: **Static Site** (gratuito). Crea la app.
5. En unos minutos tendrás una URL pública `https://<tu-app>.ondigitalocean.app`.

Cada `git push` a `main` vuelve a desplegar automáticamente.

> El archivo `.do/app.yaml` incluye una especificación lista (reemplaza `TU_USUARIO/TU_REPO`)
> si prefieres crear la app por línea de comandos con `doctl apps create --spec .do/app.yaml`.

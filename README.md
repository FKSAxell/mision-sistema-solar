# Mision Sistema Solar

Aplicacion educativa interactiva hecha con React, Vite y Tailwind CSS.

## Ejecutar localmente

Requisitos:

- Node.js 22 o superior
- npm

```bash
npm install
npm run dev
```

Para generar la version de produccion:

```bash
npm run build
```

## Publicar en GitHub Pages

Este proyecto ya incluye el workflow `.github/workflows/deploy.yml`. Cada vez que subas cambios a la rama `main`, GitHub Actions instalara dependencias, compilara la app y publicara la carpeta `dist` en GitHub Pages.

Pasos recomendados:

Si el repositorio ya esta inicializado localmente, omite la primera linea.

```bash
git init -b main
git add .
git commit -m "Configura despliegue en GitHub Pages"
git remote add origin https://github.com/TU_USUARIO/mision-sistema-solar.git
git push -u origin main
```

Despues de subir el repo, entra en GitHub a **Settings > Pages** y selecciona **GitHub Actions** como fuente si no aparece activado automaticamente.

La pagina quedara disponible en:

```text
https://TU_USUARIO.github.io/mision-sistema-solar/
```

Si usas otro nombre de repositorio, no necesitas cambiar la configuracion: `vite.config.ts` detecta el nombre del repo durante el build de GitHub Actions. Para forzar una ruta distinta, puedes definir `VITE_BASE_PATH`.

# DECANT CLUB

Tienda estática de perfumería árabe en decants de 10 ml, preparada para GitHub Pages. No necesita instalar dependencias ni ejecutar un proceso de compilación.

## Configuración antes de publicar

1. El checkout ya está configurado con `whatsappNumber: "59899734194"` y abre `https://wa.me/59899734194`.
2. El PIN actual es `7341`; cambialo en `adminPin` dentro de `index.html` si querés usar otro.
3. Revisá las imágenes en `assets/` y reemplazalas por fotos autorizadas de tus productos, conservando los nombres de archivo. El gestor del sitio permite guardar imágenes alternativas en el navegador actual, pero no actualiza los archivos del repositorio.

**Importante sobre el gestor:** GitHub Pages publica el código del sitio para todo el mundo. El PIN solo oculta el panel en la interfaz; no es una barrera de seguridad para información confidencial. Los cambios de fotos hechos desde el panel se guardan en `localStorage` del dispositivo y navegador usados.

## Publicar en GitHub Pages

1. Creá un repositorio vacío en GitHub y subí todos los archivos de esta carpeta a la rama `main`:

   ```sh
   cd /root/decant-club
   git init
   git add .
   git commit -m "Publicar DECANT CLUB"
   git branch -M main
   git remote add origin https://github.com/TU_USUARIO/TU_REPOSITORIO.git
   git push -u origin main
   ```

2. En GitHub, abrí **Settings → Pages** y elegí **GitHub Actions** como fuente de publicación.
3. El workflow `.github/workflows/deploy.yml` publica el sitio automáticamente en cada push a `main`. La URL aparece en **Settings → Pages** y en la ejecución del workflow.

### Alternativa: publicar desde la rama `main`

Si preferís no usar Actions, en **Settings → Pages → Build and deployment** elegí **Deploy from a branch**, seleccioná `main` y la carpeta `/(root)`, y guardá. `index.html` y `.nojekyll` ya están en la raíz para este modo. Elegí GitHub Actions o publicación por rama como fuente activa; no se usan a la vez.

## Funcionalidades

- Ocho decants en dos líneas: Clásica ($U 390) y Premium ($U 410).
- Pack de tres decants de Línea Clásica por $U 1.000.
- Carrito y selección de paleta guardados en el navegador.
- Checkout por WhatsApp con departamento y agencia requeridos. El costo de envío se coordina aparte.
- Gestor de fotos en `?admin=1`, con PIN y cambios locales al navegador.
- Diseño responsive y tres paletas: Oud & Azafrán, Esmeralda Árabe y Borgoña & Oud.

## Estructura

```text
.
├── .github/workflows/deploy.yml
├── .nojekyll
├── README.md
├── assets/
└── index.html
```

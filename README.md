# PlayUp

Tienda de recargas PlayUp. La versión de GitHub Pages usa `index.html` como entrada estática.

## Publicar en GitHub Pages (desde el teléfono)

1. Crea un repositorio llamado `playup` en GitHub.
2. Selecciona **Public** y crea el repositorio vacío (sin README ni plantilla).
3. Sube todos los archivos de esta carpeta a la raíz del repositorio: `index.html`, `.nojekyll`, `worker.js`, `wrangler.jsonc` y `README.md`.
4. En GitHub abre **Settings → Pages**.
5. En **Build and deployment**, selecciona **Deploy from a branch**.
6. Selecciona `main` y `/ (root)`, guarda.
7. Espera a que GitHub Pages muestre la URL pública.

## Supabase

`index.html` ya contiene la URL y la clave publishable del proyecto Supabase configurado en el archivo original. La clave publishable está diseñada para usarse en el navegador; nunca pongas aquí una `service_role` ni una secret key.

La web necesita que las tablas, políticas RLS y el bucket de Supabase estén configurados correctamente. Publicar el HTML no crea ni corrige esos recursos.

## Importante: Worker

GitHub Pages solo sirve archivos estáticos. No ejecuta `worker.js`. El archivo `worker.js` se conserva como fuente para desplegarlo por separado en Cloudflare Workers si más adelante se necesita. El `wrangler.jsonc` es configuración de Wrangler, no configuración de GitHub Pages.

## Dominio

Después de publicar, puedes configurar un dominio personalizado desde **Settings → Pages**. La dirección `usuario.github.io/playup/` será la URL inicial si el repositorio es de proyecto.

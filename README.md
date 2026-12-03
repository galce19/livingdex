# Livingdex

Tu álbum de cartas Pokémon de bolsillo: álbum con fundas configurables, Pokédex, wishlist con modo tienda y buscador de posición. Funciona sin conexión y se instala en el móvil como una app.

## Publicarla en GitHub Pages (una sola vez)

1. Crea una cuenta gratis en https://github.com si no la tienes.
2. Pulsa **New repository** (botón verde «New»).
   - Nombre: `livingdex`
   - Visibilidad: **Public** (GitHub Pages gratis necesita repositorio público; tus datos de colección NO se suben, se quedan en tu móvil).
   - Pulsa **Create repository**.
3. En el repositorio vacío, pulsa **uploading an existing file**.
4. Descomprime el ZIP y arrastra **todo el contenido de la carpeta** (no la carpeta en sí): `index.html`, `sw.js`, `manifest.webmanifest`, `pokedex.json`, los cuatro `sheet-*.png`, la carpeta `icons` y el archivo `.nojekyll`.
   - Si el arrastre no incluye `.nojekyll` (está oculto), no pasa nada: la app funciona igual.
5. Pulsa **Commit changes**.
6. Ve a **Settings → Pages**. En «Build and deployment» elige **Source: Deploy from a branch**, rama **main**, carpeta **/ (root)**, y pulsa **Save**.
7. Espera 1–2 minutos. Tu app estará en: `https://TU-USUARIO.github.io/livingdex/`

## Instalarla en el móvil

- **iPhone (Safari):** abre tu enlace → botón Compartir → **Añadir a pantalla de inicio**.
- **Android (Chrome):** abre tu enlace → menú ⋮ → **Instalar app** (o «Añadir a pantalla de inicio»).

Después de abrirla una vez con conexión, funciona sin internet.

## Pasar tu progreso desde la versión de Claude

1. En la versión de Claude: **Ajustes → Cambiar de dispositivo → Copiar código**.
2. En la app instalada: **Ajustes → Cambiar de dispositivo**, pega el código y pulsa **Importar código** → **Reemplazar todo** (o **Combinar**).

## Tus datos

Se guardan solo en el navegador del móvil donde la usas (sin cuenta). Si borras los datos del navegador o desinstalas la app, se pierden: usa **Ajustes → Exportar archivo** de vez en cuando para tener una copia.

## Actualizar la app

Si sustituyes algún archivo, cambia también en `sw.js` la línea `const VERSION = 'livingdex-v1';` por un número nuevo (`livingdex-v2`…) para que los móviles descarguen la versión nueva.

---
Datos de especies y sprites: PokeAPI. Pokémon es una marca de Nintendo, Creatures y Game Freak; esta es una herramienta personal sin relación oficial.

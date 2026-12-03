# Mi Behumax

PWA estática para entrenamientos con Behumax 450 PRO.

## Publicar en GitHub Pages
1. Crea un repositorio nuevo en GitHub, por ejemplo `mi-behumax`.
2. Descomprime este ZIP y sube **el contenido de la carpeta**, dejando `index.html` en la raíz.
3. En GitHub entra en **Settings > Pages**.
4. En **Build and deployment**, elige **Deploy from a branch**.
5. Selecciona la rama `main` y la carpeta `/ (root)`, y pulsa **Save**.
6. Espera aproximadamente 1-3 minutos y abre la dirección indicada por GitHub Pages.
7. En Android, abre esa dirección en Chrome y utiliza **Añadir a pantalla de inicio** o **Instalar aplicación**.

## Uso local
Los Service Workers necesitan HTTP/HTTPS; abrir `index.html` directamente permite revisar la interfaz, pero no instala la PWA. Para una prueba local puede usarse `python -m http.server 8080` en esta carpeta y abrir `http://localhost:8080`.

## Datos
Los datos se guardan en `localStorage` del navegador. Antes de borrar datos del navegador, usa **Configuración > Exportar JSON**. Una actualización que conserve el mismo origen web mantiene los datos. La función `migrate()` de `app.js` centraliza futuras migraciones.

## Alcance visual
La ficha completa con ilustraciones se ha aplicado primero a **Press de pecho**, tal como se pidió. El resto de ejercicios incluye nombre, grupo, músculos, precauciones e instrucciones, listo para ampliar tras aprobar este sistema visual.

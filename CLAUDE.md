# Casa en Orden

- Toda la app está en `www/index.html` (HTML, CSS y JS sin dependencias ni build). Se empaqueta con Capacitor 7 como APK de Android.
- Textos en español rioplatense (voseo), tono tranquilo y amable.
- Los datos viven en `localStorage` (clave `casa-en-orden`). Cualquier cambio en la forma de los datos tiene que seguir leyendo los datos guardados de versiones anteriores.
- No tocar `firma/debug.keystore` ni las líneas `const APK_VERSION=0;` y `const APK_NATIVE='';`: el workflow las reemplaza.
- El repo tiene que seguir siendo público para que funcione la actualización desde la app.
- Para probar: abrir `www/index.html` en un navegador (Playwright sirve).

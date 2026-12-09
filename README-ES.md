# Clicker Humans — proyecto Android

Este proyecto contiene el HTML que enviaste, preparado como aplicación Android mediante Capacitor.

## Importante sobre el juego original

El HTML carga Three.js r128 desde CDNJS y las fuentes Press Start 2P / VT323 desde Google Fonts.
Por tanto, esta primera versión necesita conexión a Internet para cargar esos recursos externos.
Si no hay conexión, el propio juego muestra el mensaje de que no pudo cargar el 3D.

El resto del HTML y su lógica se conserva en `www/index.html`.

## Generar el APK desde un iPhone (compilación en la nube)

1. Crea una cuenta en GitHub si todavía no tienes.
2. Crea un repositorio nuevo, por ejemplo `clicker-humans-android`.
3. Sube el contenido de este ZIP al repositorio (no subas el ZIP como un único archivo: extrae primero su contenido).
4. En GitHub abre la pestaña **Actions**.
5. Selecciona **Build Clicker Humans APK**.
6. Pulsa **Run workflow** y confirma.
7. Cuando termine correctamente, abre la ejecución y descarga el artefacto **Clicker-Humans-APK**.
8. Dentro encontrarás `app-debug.apk`. Descárgalo en tu Android y ábrelo para instalarlo. Puede que Android te pida permitir la instalación desde esa fuente.

## Nota sobre publicación y firma

Este flujo genera un APK de depuración para pruebas e instalación directa. No es todavía una versión de lanzamiento firmada para distribución pública. Para una versión de lanzamiento habrá que crear una clave de firma y configurar el firmado de Android.

## Identidad de la aplicación

- Nombre: Clicker Humans
- ID: `com.clickerhumans.game`

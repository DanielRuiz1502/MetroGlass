# MetroGlass

MetroGlass es un fork de [Metrolist](https://github.com/MetrolistGroup/Metrolist) para Android que rediseña la navegación y el minirreproductor con una interfaz de cristal. No reemplaza el motor de reproducción de Metrolist.

## Qué cambia

- **Navegación arrastrable:** mové el indicador hacia otra pestaña y soltalo para abrirla. Tocar las pestañas sigue funcionando.
- **Minirreproductor y botones de cristal:** comparten el tratamiento visual, sin cambiar sus acciones de reproducción.

Los cambios de interfaz están documentados en el [PR #3](https://github.com/DanielRuiz1502/MetroGlass/pull/3).

## Beta de Android

Consultá [Releases](https://github.com/DanielRuiz1502/MetroGlass/releases) para ver los prelanzamientos y sus APK. La beta requiere Android 8.0 (API 26) o posterior. Usa un identificador distinto del de Metrolist para instalarse junto al original. La variante beta no incluye Google Cast ni el actualizador de Metrolist.

La barra y la reproducción básica (reproducir, pausar y reanudar) se probaron en un Redmi Note 14 4G. Se ejecutaron 206 pruebas automatizadas de la app y 32 de InnerTube. Sigue siendo una versión de prueba y no se verificó en todos los dispositivos.

## Compilar una APK de prueba

Con JDK 21 y Android SDK 37:

```sh
METROLIST_APPLICATION_ID=io.github.danielruiz1502.metroglass.beta \
METROLIST_APP_NAME='MetroGlass Beta' \
./gradlew :app:assembleIzzyDebug
```

Una compilación local puede tener una firma distinta de la APK descargada. No desinstalés tu reproductor habitual para instalarla.

## Créditos y licencia

El código base y el motor provienen de [Metrolist](https://github.com/MetrolistGroup/Metrolist) y sus colaboradores. MetroGlass conserva la [licencia GNU GPL v3](LICENSE) y los avisos originales. Para detalles del motor y sus funciones, consultá la [documentación de Metrolist](https://github.com/MetrolistGroup/Metrolist#readme).

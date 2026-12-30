# RouteViajero · Descarga de prueba

Repositorio público **solo para distribuir el APK** de RouteViajero. El código fuente permanece en un repositorio privado.

La página se publica con GitHub Pages desde la carpeta `docs` de la rama `main`. No se incluye el historial Git ni los archivos del proyecto Android.

- Instalable: [RouteViajero v9.46.0 para Android 8.0 o posterior](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.46.0.apk).
- Instrucciones e integridad: [página de descarga](https://memory1983.github.io/routeviajero-android/).
- SHA-256: `23537ECE5BBD361856B95BB1F7357C3FF08705714D4CD21A32C54F8702E7F52D`.
- Recuperación: [RouteViajero v9.45.0](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.45.0.apk).

Versión de pruebas `9.46.0` (`versionCode` 55). Se publica como último APK y se conserva la versión anterior 9.45.0 para recuperación; ambas comparten firma y aplicación, por lo que actualizar conserva los viajes.

Novedades principales de la v9.46.0: tras crear el viaje se pueden añadir, cambiar o quitar bloques de «Compras» o «Tiempo libre» desde el menú de opciones de cada día del itinerario, sin volver al asistente. El bloque ocupa el final de la jornada (1, 2 o 3 horas), se guarda en las preferencias del viaje y se inserta en el día con una transacción atómica; si las visitas o comidas actuales no caben, no se cambia nada y se explica el motivo. Validado en emulador: bloque de Compras de 1 h añadido al día 4 a las 18:00 y persistido en Room. Se mantienen la llegada y salida en viajes de un solo día, la selección de lugares de Descubrir acotada por duración (12 lugares para un día en Pisa en vez de 82), la separación entre filtros activos y selección, el horario real de restaurantes al editar y replanificar, el fin de jornada unificado con el ritmo por fecha, el resumen de gastos del viaje, los gastos en otras divisas con Room v17, el or-opt, el desglose por categoría, el cambio de fecha, las categorías, las vistas previas de Hoy, las rotaciones de tres días, el radar «Cerca de ti», la optimización y el resto de mejoras anteriores.

Es una compilación release con la firma de depuración que usa el proyecto actualmente. No es una publicación de Google Play.

# RouteViajero · Descarga de prueba

Repositorio público **solo para distribuir el APK** de RouteViajero. El código fuente permanece en un repositorio privado.

La página se publica con GitHub Pages desde la carpeta `docs` de la rama `main`. No se incluye el historial Git ni los archivos del proyecto Android.

- Instalable: [RouteViajero v9.51.0 para Android 8.0 o posterior](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.51.0.apk).
- Instrucciones e integridad: [página de descarga](https://memory1983.github.io/routeviajero-android/).
- SHA-256: `49FFF5B2E784ACF549705D3636ADA8A58A41F3924E0359CBE1925123750DA1C8`.
- Recuperación: [RouteViajero v9.50.0](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.50.0.apk).

Versión de pruebas `9.51.0` (`versionCode` 60). Se publica como último APK y se conserva la versión anterior 9.50.0 para recuperación; ambas comparten firma y aplicación, por lo que actualizar conserva los viajes.

Novedades principales de la v9.51.0: eliminar una parada desde el menú de la lista del día ya no se ejecuta con un solo toque. Se abre la misma confirmación que en la ficha de la parada seleccionada («¿Eliminar «…»?», aviso de que no se puede deshacer y botones Cancelar/Eliminar), mediante un diálogo único compartido. Además, «Eliminar parada» deja de ofrecerse en paradas fijas o ya visitadas, que no se pueden borrar. Validado en emulador: al pulsar «Eliminar parada» en Galería Uffizi se abrió la confirmación; al cancelar, la parada mantuvo su duración de 1 h 35 min, su nota y el bloque de Compras de las 18:00. Se mantienen las mejoras anteriores: ritmo por día editable desde el itinerario, notas personales en paradas, duraciones personalizadas 5–720 min, añadir lugares guardados de Descubrir a un día concreto, bloques de compras y tiempo libre editables, llegada y salida en viajes de un solo día, selección de lugares acotada por duración, fin de jornada unificado, resumen de gastos, gastos en otras divisas con Room v17, or-opt, vistas previas de Hoy, rotaciones de tres días, radar «Cerca de ti» y el resto de mejoras anteriores.

Es una compilación release con la firma de depuración que usa el proyecto actualmente. No es una publicación de Google Play.

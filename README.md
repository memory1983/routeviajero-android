# RouteViajero · Descarga de prueba

Repositorio público **solo para distribuir el APK** de RouteViajero. El código fuente permanece en un repositorio privado.

La página se publica con GitHub Pages desde la carpeta `docs` de la rama `main`. No se incluye el historial Git ni los archivos del proyecto Android.

- Instalable: [RouteViajero v9.48.0 para Android 8.0 o posterior](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.48.0.apk).
- Instrucciones e integridad: [página de descarga](https://memory1983.github.io/routeviajero-android/).
- SHA-256: `939499B01880EF2543E27060F18805B8A796FDCE8540E060DE7440C0C75F3D9B`.
- Recuperación: [RouteViajero v9.47.0](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.47.0.apk).

Versión de pruebas `9.48.0` (`versionCode` 57). Se publica como último APK y se conserva la versión anterior 9.47.0 para recuperación; ambas comparten firma y aplicación, por lo que actualizar conserva los viajes.

Novedades principales de la v9.48.0: el diálogo de duración de una parada, compartido por la lista del día y la ficha de la parada seleccionada, permite elegir una duración frecuente o escribir cualquier duración personalizada entre 5 y 720 minutos. Al guardar se recalcula el reloj del día respetando horarios, comidas y reservas, y se conserva la duración exacta en Room; si no cabe, no se cambia nada y se explica el motivo. Validado en emulador: Galería Uffizi pasó de 180 a 95 minutos (1 h 35 min) desde el menú de la parada, manteniendo las 09:00 y el bloque de Compras de las 18:00; la entrada inválida «999» mostró el aviso y no cerró el diálogo. Se mantienen las mejoras anteriores: añadir lugares guardados de Descubrir a un día concreto, bloques de compras y tiempo libre editables desde el itinerario, llegada y salida en viajes de un solo día, selección de lugares de Descubrir acotada por duración, separación entre filtros activos y selección, horario real de restaurantes, fin de jornada unificado con el ritmo por fecha, resumen de gastos del viaje, gastos en otras divisas con Room v17, or-opt, desglose por categoría, cambio de fecha, categorías, vistas previas de Hoy, rotaciones de tres días, radar «Cerca de ti», optimización y el resto de mejoras anteriores.

Es una compilación release con la firma de depuración que usa el proyecto actualmente. No es una publicación de Google Play.

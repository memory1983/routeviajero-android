# RouteViajero · Descarga de prueba

Repositorio público **solo para distribuir el APK** de RouteViajero. El código fuente permanece en un repositorio privado.

La página se publica con GitHub Pages desde la carpeta `docs` de la rama `main`. No se incluye el historial Git ni los archivos del proyecto Android.

- Instalable: [RouteViajero v9.47.0 para Android 8.0 o posterior](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.47.0.apk).
- Instrucciones e integridad: [página de descarga](https://memory1983.github.io/routeviajero-android/).
- SHA-256: `F0C31336E24CCC0E52C3362FADEA1D6D6655FBEBF72C42D193152CBAB3004D05`.
- Recuperación: [RouteViajero v9.46.0](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.46.0.apk).

Versión de pruebas `9.47.0` (`versionCode` 56). Se publica como último APK y se conserva la versión anterior 9.46.0 para recuperación; ambas comparten firma y aplicación, por lo que actualizar conserva los viajes.

Novedades principales de la v9.47.0: el menú de cada día del itinerario permite añadir un lugar guardado en Descubrir a esa fecha concreta («Añadir lugar guardado…»). El selector muestra solo lugares guardados que aún no están en el plan y pertenecen al destino, con su categoría, duración estimada y marca de imprescindible. Al elegir uno se coloca en el mejor hueco del día respetando horarios de apertura, comidas, reservas fijas, visitas completadas, ventana de la jornada y límite diario de caminata, y se guarda con una transacción atómica; si no cabe, no se cambia nada y se explica el motivo. Se evitan duplicados y el lugar deja de figurar como «Sin hueco suficiente». Validado en emulador: Galería Uffizi se añadió al día 4 a las 09:00 conservando el bloque de Compras de las 18:00, y Galería de la Academia se rechazó sin cambios en el día 2, ya lleno. Se mantienen las mejoras anteriores: bloques de compras y tiempo libre editables desde el itinerario, llegada y salida en viajes de un solo día, selección de lugares de Descubrir acotada por duración, separación entre filtros activos y selección, horario real de restaurantes, fin de jornada unificado con el ritmo por fecha, resumen de gastos del viaje, gastos en otras divisas con Room v17, or-opt, desglose por categoría, cambio de fecha, categorías, vistas previas de Hoy, rotaciones de tres días, radar «Cerca de ti», optimización y el resto de mejoras anteriores.

Es una compilación release con la firma de depuración que usa el proyecto actualmente. No es una publicación de Google Play.

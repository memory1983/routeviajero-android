# RouteViajero · Descarga de prueba

Repositorio público **solo para distribuir el APK** de RouteViajero. El código fuente permanece en un repositorio privado.

La página se publica con GitHub Pages desde la carpeta `docs` de la rama `main`. No se incluye el historial Git ni los archivos del proyecto Android.

- Instalable: [RouteViajero v9.49.0 para Android 8.0 o posterior](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.49.0.apk).
- Instrucciones e integridad: [página de descarga](https://memory1983.github.io/routeviajero-android/).
- SHA-256: `26C8C945DDD131E7215018C4E226EB1D52A5649FE66D1E697202B63F82C0DED4`.
- Recuperación: [RouteViajero v9.48.0](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.48.0.apk).

Versión de pruebas `9.49.0` (`versionCode` 58). Se publica como último APK y se conserva la versión anterior 9.48.0 para recuperación; ambas comparten firma y aplicación, por lo que actualizar conserva los viajes.

Novedades principales de la v9.49.0: cada parada del itinerario permite añadir, editar o quitar una nota personal (por ejemplo, número de reserva, hora de entrada o recordatorio) desde el menú de la parada o desde la ficha de la parada seleccionada. La nota se muestra en la tarjeta de la lista y en la ficha, se guarda en Room con una escritura condicional que no recalcula horarios ni avanza la revisión de la fila, y si la nota cambió desde que se leyó la parada se rechaza el cambio sin sobrescribirla. Validado en emulador: a Galería Uffizi (1 h 35 min a las 09:00) se le añadió la nota «Reserva 1234 - entrada 10:00», que apareció en la lista y en la ficha sin alterar la duración, la hora ni el bloque de Compras de las 18:00. Se mantienen las mejoras anteriores: duraciones personalizadas entre 5 y 720 minutos, añadir lugares guardados de Descubrir a un día concreto, bloques de compras y tiempo libre editables desde el itinerario, llegada y salida en viajes de un solo día, selección de lugares de Descubrir acotada por duración, separación entre filtros activos y selección, horario real de restaurantes, fin de jornada unificado con el ritmo por fecha, resumen de gastos del viaje, gastos en otras divisas con Room v17, or-opt, desglose por categoría, cambio de fecha, categorías, vistas previas de Hoy, rotaciones de tres días, radar «Cerca de ti», optimización y el resto de mejoras anteriores.

Es una compilación release con la firma de depuración que usa el proyecto actualmente. No es una publicación de Google Play.

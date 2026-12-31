# RouteViajero · Descarga de prueba

Repositorio público **solo para distribuir el APK** de RouteViajero. El código fuente permanece en un repositorio privado.

La página se publica con GitHub Pages desde la carpeta `docs` de la rama `main`. No se incluye el historial Git ni los archivos del proyecto Android.

- Instalable: [RouteViajero v9.54.0 para Android 8.0 o posterior](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.54.0.apk).
- Instrucciones e integridad: [página de descarga](https://memory1983.github.io/routeviajero-android/).
- SHA-256: `603DCCC023FDD2BF576F2E0A265F3FD26DF70FA830185D6D74D6AAEA48190ADD`.
- Recuperación: [RouteViajero v9.53.0](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.53.0.apk).

Versión de pruebas `9.54.0` (`versionCode` 63). Se publica como último APK y se conserva la versión anterior 9.53.0 para recuperación; ambas comparten firma y aplicación, por lo que actualizar conserva los viajes.

Novedades principales de la v9.54.0: los viajes anteriores se pueden archivar desde el menú de su tarjeta y consultar en una sección plegable «Ver viajes archivados (N)» al final de «Tus viajes»; desde ahí se pueden abrir, renombrar, desarchivar o eliminar. Archivar no borra destinos, preferencias, itinerario, decisiones ni gastos. Si todos los viajes están archivados, la pantalla lo explica y permite restaurar o crear otro. Además, la tarjeta de sesión del perfil ya no promete una sincronización inexistente. Validado con pruebas JVM/Robolectric (`TripArchiveTest`, 3 pruebas; 492 JVM en total) y en emulador API 36: actualización desde 9.53.0 conservando 7 viajes, 4 gastos y Room v17, archivado y restaurado real de Oporto con las fechas ajustadas temporalmente a un viaje pasado y restauradas al terminar. Se mantienen las mejoras anteriores: renombrar viaje, reordenación de visitas del mismo día al reorganizar varios días, confirmación antes de eliminar una parada, ritmo por día editable, notas personales en paradas, duraciones personalizadas 5-720 min, añadir lugares guardados a un día concreto, bloques de compras y tiempo libre editables, llegada y salida en viajes de un solo día, selección de lugares acotada por duración, fin de jornada unificado, resumen de gastos, gastos en otras divisas con Room v17, or-opt, vistas previas de Hoy, rotaciones de tres días, radar «Cerca de ti» y el resto de mejoras anteriores.

Es una compilación release con la firma de depuración que usa el proyecto actualmente. No es una publicación de Google Play.

# RouteViajero · Descarga de prueba

Repositorio público **solo para distribuir el APK** de RouteViajero. El código fuente permanece en un repositorio privado.

La página se publica con GitHub Pages desde la carpeta `docs` de la rama `main`. No se incluye el historial Git ni los archivos del proyecto Android.

- Instalable: [RouteViajero v9.72.0 para Android 8.0 o posterior](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.72.0.apk).
- Instrucciones e integridad: [página de descarga](https://memory1983.github.io/routeviajero-android/).
- SHA-256: `253269AAD9F8F350104C0146DC3694A28B5A82CFB99A1610AA321074702C51C3`.
- Recuperación: [RouteViajero v9.71.0](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.71.0.apk).

Versión de pruebas `9.72.0` (`versionCode` 81). Se publica como último APK y se conserva la versión anterior 9.71.0 para recuperación; ambas comparten firma y aplicación, por lo que actualizar conserva los viajes.

Novedades principales de la v9.72.0: la app recuerda el último viaje abierto entre reinicios para las pestañas Descubrir e Itinerario y lo usa si sigue existiendo; si no, mantiene la regla del viaje en curso o el próximo por fecha. Validado con 517 pruebas JVM (`TripPhaseClassifierTest` +1) y en emulador API 36: actualización desde 9.71.0 conservando 11 viajes, 4 gastos y Room v17; tras abrir un viaje, cerrar y reabrir la app, Descubrir mantiene ese viaje. Se mantienen las mejoras anteriores: París, Roma, Lisboa, Madrid y Washington en el catálogo local con fotos verificadas empaquetadas, estilo del mapa según la paleta de la app, búsqueda local de ciudades por nombre, país o clave interna, diálogos largos del itinerario desplazables, cabecera del día legible con fuentes grandes, aviso «Sin hueco suficiente» sin restaurantes ni identificadores internos, puntos suspensivos en títulos y textos largos, preparación sin conexión con fotos empaquetadas contadas sin red, Hoy e Itinerario sin parpadeo inicial, destinos consecutivos sin solape, itinerario compartido, archivado y restaurado, renombrado, reordenación de visitas, ritmo por día, notas personales, duraciones personalizadas, bloques de compras y tiempo libre, resumen de gastos, divisas con Room v17, radar «Cerca de ti» y el resto de mejoras anteriores.

Es una compilación release con la firma de depuración que usa el proyecto actualmente. No es una publicación de Google Play.

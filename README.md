# RouteViajero · Descarga de prueba

Repositorio público **solo para distribuir el APK** de RouteViajero. El código fuente permanece en un repositorio privado.

La página se publica con GitHub Pages desde la carpeta `docs` de la rama `main`. No se incluye el historial Git ni los archivos del proyecto Android.

- Instalable: [RouteViajero v9.70.0 para Android 8.0 o posterior](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.70.0.apk).
- Instrucciones e integridad: [página de descarga](https://memory1983.github.io/routeviajero-android/).
- SHA-256: `383C4792AEC99B86014F81D299C4262C42815B57EB001A0A63790FDB659B7F0E`.
- Recuperación: [RouteViajero v9.69.0](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.69.0.apk).

Versión de pruebas `9.70.0` (`versionCode` 79). Se publica como último APK y se conserva la versión anterior 9.69.0 para recuperación; ambas comparten firma y aplicación, por lo que actualizar conserva los viajes.

Novedades principales de la v9.70.0: el estilo del mapa sigue la paleta activa de la app (Claro/Oscuro/Sistema) y no solo el modo noche del sistema. Validado con 515 pruebas JVM (`DayPaletteTest` +1) y en emulador API 36: actualización desde 9.69.0 conservando 11 viajes, 4 gastos y Room v17; con modo noche del sistema y la app en «Claro» el mapa usó el fondo claro (#FAFBFA). Se mantienen las mejoras anteriores: búsqueda local de ciudades por nombre, país o clave interna, Roma, Lisboa, Madrid y Washington en el catálogo local con fotos verificadas empaquetadas, diálogos largos del itinerario desplazables, cabecera del día legible con fuentes grandes, aviso «Sin hueco suficiente» sin restaurantes ni identificadores internos, puntos suspensivos en títulos y textos largos, preparación sin conexión con fotos empaquetadas contadas sin red, Hoy e Itinerario sin parpadeo inicial, destinos consecutivos sin solape, itinerario compartido, archivado y restaurado, renombrado, reordenación de visitas, ritmo por día, notas personales, duraciones personalizadas, bloques de compras y tiempo libre, resumen de gastos, divisas con Room v17, radar «Cerca de ti» y el resto de mejoras anteriores.

Es una compilación release con la firma de depuración que usa el proyecto actualmente. No es una publicación de Google Play.

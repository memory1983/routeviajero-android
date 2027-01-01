# RouteViajero · Descarga de prueba

Repositorio público **solo para distribuir el APK** de RouteViajero. El código fuente permanece en un repositorio privado.

La página se publica con GitHub Pages desde la carpeta `docs` de la rama `main`. No se incluye el historial Git ni los archivos del proyecto Android.

- Instalable: [RouteViajero v9.64.0 para Android 8.0 o posterior](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.64.0.apk).
- Instrucciones e integridad: [página de descarga](https://memory1983.github.io/routeviajero-android/).
- SHA-256: `6B1401D6E3B93E8112A770E1AE75A7658573CBB6653D5C9A3D51C4A3B0102470`.
- Recuperación: [RouteViajero v9.63.0](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.63.0.apk).

Versión de pruebas `9.64.0` (`versionCode` 73). Se publica como último APK y se conserva la versión anterior 9.63.0 para recuperación; ambas comparten firma y aplicación, por lo que actualizar conserva los viajes.

Novedades principales de la v9.64.0: al recargar el itinerario solo los lugares guardados pendientes figuran como «Sin hueco suficiente», con su nombre real y su motivo; los restaurantes guardados ya no se listan con su id interno. Los títulos y textos largos de la cabecera del itinerario, el panel inferior del mapa y la tarjeta de viaje usan puntos suspensivos. Validado con 511 pruebas JVM (`MapDragOrderTest` +1) y en emulador API 36: actualización desde 9.63.0 conservando 7 viajes, 4 gastos y Room v17. Se mantienen las mejoras anteriores: preparación sin conexión con fotos empaquetadas contadas sin red, Hoy e Itinerario sin parpadeo inicial, destinos consecutivos sin solape, añadir viajes de ejemplo que falten, fotos empaquetadas de Madrid y Washington, catálogo local de cuatro ciudades, búsqueda local inmediata, fotos verificadas de Wikimedia Commons, itinerario compartido con duraciones y precios, archivar y restaurar viajes, renombrar viaje, reordenación de visitas del mismo día al reorganizar varios días, confirmación antes de eliminar una parada, ritmo por día editable, notas personales, duraciones personalizadas 5-720 min, añadir lugares guardados a un día concreto, bloques de compras y tiempo libre editables, llegada y salida, selección acotada, fin de jornada unificado, resumen de gastos, gastos en otras divisas con Room v17, or-opt, vistas previas de Hoy, rotaciones de tres días, radar «Cerca de ti» y el resto de mejoras anteriores.

Es una compilación release con la firma de depuración que usa el proyecto actualmente. No es una publicación de Google Play.

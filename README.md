# RouteViajero · Descarga de prueba

Repositorio público **solo para distribuir el APK** de RouteViajero. El código fuente permanece en un repositorio privado.

La página se publica con GitHub Pages desde la carpeta `docs` de la rama `main`. No se incluye el historial Git ni los archivos del proyecto Android.

- Instalable: [RouteViajero v9.63.0 para Android 8.0 o posterior](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.63.0.apk).
- Instrucciones e integridad: [página de descarga](https://memory1983.github.io/routeviajero-android/).
- SHA-256: `B4E8F6EFEF27DACC0B0A5C8889E9249A07AF7AB97669C86BBCA84AD628810EAA`.
- Recuperación: [RouteViajero v9.62.0](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.62.0.apk).

Versión de pruebas `9.63.0` (`versionCode` 72). Se publica como último APK y se conserva la versión anterior 9.62.0 para recuperación; ambas comparten firma y aplicación, por lo que actualizar conserva los viajes.

Novedades principales de la v9.63.0: la preparación sin conexión reconoce las fotos empaquetadas en el APK y las cuenta como disponibles sin pedirlas a la red; solo intenta descargar las externas. En emulador sin DNS, «Preparar viaje sin conexión» mostró «Fotos: 24 de 24 descargadas o ya en caché; 0 no disponibles». Validado con 510 pruebas JVM (`OfflineTripPreparationTest` +1) y en emulador API 36: actualización desde 9.62.0 conservando 7 viajes, 4 gastos y Room v17. Se mantienen las mejoras anteriores: Hoy e Itinerario sin parpadeo inicial, destinos consecutivos sin solape, añadir viajes de ejemplo que falten, fotos empaquetadas de Madrid y Washington, catálogo local de cuatro ciudades, búsqueda local inmediata, fotos verificadas de Wikimedia Commons, itinerario compartido con duraciones y precios, archivar y restaurar viajes, renombrar viaje, reordenación de visitas del mismo día al reorganizar varios días, confirmación antes de eliminar una parada, ritmo por día editable, notas personales, duraciones personalizadas 5-720 min, añadir lugares guardados a un día concreto, bloques de compras y tiempo libre editables, llegada y salida, selección acotada, fin de jornada unificado, resumen de gastos, gastos en otras divisas con Room v17, or-opt, vistas previas de Hoy, rotaciones de tres días, radar «Cerca de ti» y el resto de mejoras anteriores.

Es una compilación release con la firma de depuración que usa el proyecto actualmente. No es una publicación de Google Play.

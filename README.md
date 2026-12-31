# RouteViajero · Descarga de prueba

Repositorio público **solo para distribuir el APK** de RouteViajero. El código fuente permanece en un repositorio privado.

La página se publica con GitHub Pages desde la carpeta `docs` de la rama `main`. No se incluye el historial Git ni los archivos del proyecto Android.

- Instalable: [RouteViajero v9.59.0 para Android 8.0 o posterior](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.59.0.apk).
- Instrucciones e integridad: [página de descarga](https://memory1983.github.io/routeviajero-android/).
- SHA-256: `43F3BAFB78403310095F6B1E749947C68CB32B71ABA8D32B4E6937BEBCEE92B8`.
- Recuperación: [RouteViajero v9.58.0](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.58.0.apk).

Versión de pruebas `9.59.0` (`versionCode` 68). Se publica como último APK y se conserva la versión anterior 9.58.0 para recuperación; ambas comparten firma y aplicación, por lo que actualizar conserva los viajes.

Novedades principales de la v9.59.0: «Tus viajes» muestra «Añadir viajes de ejemplo que falten» cuando ya existen viajes pero faltan los cuatro ejemplos (Florencia, Oporto, Madrid y Washington D. C.), permitiendo cargar los nuevos sin borrar los existentes y conservando los ya presentes. Validado con 506 pruebas JVM (`SampleTripsTest` +1 de idempotencia) y en emulador API 36: actualización desde 9.58.0 conservando 7 viajes, 4 gastos y Room v17; al pulsar el botón se añadieron los ejemplos de Madrid y Washington (9 viajes y 4 gastos) con sus portadas fotográficas. Se mantienen las mejoras anteriores: fotos empaquetadas de Madrid y Washington, catálogo local de cuatro ciudades, búsqueda local inmediata, fotos verificadas de Wikimedia Commons, itinerario compartido con duraciones y precios, archivar y restaurar viajes, renombrar viaje, reordenación de visitas del mismo día al reorganizar varios días, confirmación antes de eliminar una parada, ritmo por día editable, notas personales, duraciones personalizadas 5-720 min, añadir lugares guardados a un día concreto, bloques de compras y tiempo libre editables, llegada y salida, selección acotada, fin de jornada unificado, resumen de gastos, gastos en otras divisas con Room v17, or-opt, vistas previas de Hoy, rotaciones de tres días, radar «Cerca de ti» y el resto de mejoras anteriores.

Es una compilación release con la firma de depuración que usa el proyecto actualmente. No es una publicación de Google Play.

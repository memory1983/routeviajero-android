# RouteViajero · Descarga de prueba

Repositorio público **solo para distribuir el APK** de RouteViajero. El código fuente permanece en un repositorio privado.

La página se publica con GitHub Pages desde la carpeta `docs` de la rama `main`. No se incluye el historial Git ni los archivos del proyecto Android.

- Instalable: [RouteViajero v9.58.0 para Android 8.0 o posterior](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.58.0.apk).
- Instrucciones e integridad: [página de descarga](https://memory1983.github.io/routeviajero-android/).
- SHA-256: `D41D95C0A48CAC70471100E8030426991A47EB1F17EB0E1D950BA87E1DE09BC2`.
- Recuperación: [RouteViajero v9.57.0](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.57.0.apk).

Versión de pruebas `9.58.0` (`versionCode` 67). Se publica como último APK y se conserva la versión anterior 9.57.0 para recuperación; ambas comparten firma y aplicación, por lo que actualizar conserva los viajes.

Novedades principales de la v9.58.0: las 28 fotos nuevas de Madrid y Washington D. C. (22 lugares y 6 restaurantes) se empaquetan en el APK y se mapean en `BundledPhotos`, de modo que las tarjetas muestran fotografía aunque no haya red o DNS; validado en emulador sin DNS creando un viaje a Madrid y viendo la tarjeta del Prado con foto. Nueva prueba `BundledPhotosTest` exige que todas las fotos del catálogo tengan asset local. Total: 505 pruebas JVM (0 fallos) y Lint sin errores. Se mantienen las mejoras anteriores: catálogo local de Florencia, Oporto, Madrid y Washington D. C., cuatro viajes de ejemplo, búsqueda local inmediata, fotos verificadas de Wikimedia Commons, itinerario compartido con duraciones y precios, archivar y restaurar viajes, renombrar viaje, reordenación de visitas del mismo día al reorganizar varios días, confirmación antes de eliminar una parada, ritmo por día editable, notas personales, duraciones personalizadas 5-720 min, añadir lugares guardados a un día concreto, bloques de compras y tiempo libre editables, llegada y salida, selección acotada, fin de jornada unificado, resumen de gastos, gastos en otras divisas con Room v17, or-opt, vistas previas de Hoy, rotaciones de tres días, radar «Cerca de ti» y el resto de mejoras anteriores.

Es una compilación release con la firma de depuración que usa el proyecto actualmente. No es una publicación de Google Play.

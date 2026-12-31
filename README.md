# RouteViajero · Descarga de prueba

Repositorio público **solo para distribuir el APK** de RouteViajero. El código fuente permanece en un repositorio privado.

La página se publica con GitHub Pages desde la carpeta `docs` de la rama `main`. No se incluye el historial Git ni los archivos del proyecto Android.

- Instalable: [RouteViajero v9.55.0 para Android 8.0 o posterior](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.55.0.apk).
- Instrucciones e integridad: [página de descarga](https://memory1983.github.io/routeviajero-android/).
- SHA-256: `38924BB54D178B7F0CB9A758F1EE0856DFD2BB740163C8B9CBBC63124A9D03F8`.
- Recuperación: [RouteViajero v9.54.0](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.54.0.apk).

Versión de pruebas `9.55.0` (`versionCode` 64). Se publica como último APK y se conserva la versión anterior 9.54.0 para recuperación; ambas comparten firma y aplicación, por lo que actualizar conserva los viajes.

Novedades principales de la v9.55.0: el itinerario compartido incluye ahora la duración de cada parada, el precio de entrada solo si consta («gratis» o importe con formato local) y la ciudad de cada jornada en viajes con varios destinos. Tanto «Compartir itinerario» como «Compartir este día» pasan los precios conocidos del catálogo y omiten los no confirmados. Se mantiene la privacidad: nunca se comparten alojamiento, dirección, notas personales ni identificadores internos. Validado con pruebas JVM/Robolectric (`ItinerarySharingTest`, 3 pruebas; 495 JVM en total) y en emulador API 36: actualización desde 9.54.0 conservando 7 viajes, 4 gastos y Room v17; el selector nativo mostró el texto con duraciones y precios reales y sin la nota personal de Galería Uffizi. Se mantienen las mejoras anteriores: archivar y restaurar viajes, renombrar viaje, reordenación de visitas del mismo día al reorganizar varios días, confirmación antes de eliminar una parada, ritmo por día editable, notas personales en paradas, duraciones personalizadas 5-720 min, añadir lugares guardados a un día concreto, bloques de compras y tiempo libre editables, llegada y salida en viajes de un solo día, selección de lugares acotada por duración, fin de jornada unificado, resumen de gastos, gastos en otras divisas con Room v17, or-opt, vistas previas de Hoy, rotaciones de tres días, radar «Cerca de ti» y el resto de mejoras anteriores.

Es una compilación release con la firma de depuración que usa el proyecto actualmente. No es una publicación de Google Play.

# RouteViajero · Descarga de prueba

Repositorio público **solo para distribuir el APK** de RouteViajero. El código fuente permanece en un repositorio privado.

La página se publica con GitHub Pages desde la carpeta `docs` de la rama `main`. No se incluye el historial Git ni los archivos del proyecto Android.

- Instalable: [RouteViajero v9.74.0 para Android 8.0 o posterior](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.74.0.apk).
- Instrucciones e integridad: [página de descarga](https://memory1983.github.io/routeviajero-android/).
- SHA-256: `22FAC21720181CF6CE701B3DCF6F130791F3ADBD8C293F02B12DDD492FA2BF8B`.
- Recuperación: [RouteViajero v9.72.0](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.72.0.apk).

Versión de pruebas `9.74.0` (`versionCode` 83). Se publica como último APK y se conserva la versión anterior publicada 9.72.0 para recuperación; ambas comparten firma y aplicación, por lo que actualizar conserva los viajes.

Novedades principales de la v9.74.0: las ciudades externas como Venecia reciben fotos libres de Wikipedia/Wikimedia Commons con autor, licencia y fuente verificados (y caché local por ciudad); la preparación sin conexión cuenta todas las fotos empaquetadas sin aplicarles el límite de descargas externas; se mantiene el último viaje abierto recordado entre reinicios. Validado con 522 pruebas JVM (`OsmPhotoResolverTest` 4, `OfflineTripPreparationTest` +1, `TripPhaseClassifierTest` +1) y en emulador API 36: actualización desde 9.72.0 conservando los viajes, 4 gastos y Room v17; en Florencia la preparación sin conexión mostró «Fotos: 28 de 28 descargadas o ya en caché; 0 no disponibles». El emulador sin DNS no permite validar la carga en vivo de Venecia; la consulta real a Wikipedia para «Ponte di Rialto» devolvió su artículo y foto. Se mantienen las mejoras anteriores: París, Roma, Lisboa, Madrid y Washington en el catálogo local con fotos verificadas empaquetadas, estilo del mapa según la paleta de la app, búsqueda local de ciudades por nombre, país o clave interna, diálogos largos del itinerario desplazables, cabecera del día legible con fuentes grandes, aviso «Sin hueco suficiente» sin restaurantes ni identificadores internos, puntos suspensivos en títulos y textos largos, Hoy e Itinerario sin parpadeo inicial, destinos consecutivos sin solape, itinerario compartido, archivado y restaurado, renombrado, reordenación de visitas, ritmo por día, notas personales, duraciones personalizadas, bloques de compras y tiempo libre, resumen de gastos, divisas con Room v17, radar «Cerca de ti» y el resto de mejoras anteriores.

Es una compilación release con la firma de depuración que usa el proyecto actualmente. No es una publicación de Google Play.

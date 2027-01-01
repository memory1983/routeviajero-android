# RouteViajero · Descarga de prueba

Repositorio público **solo para distribuir el APK** de RouteViajero. El código fuente permanece en un repositorio privado.

La página se publica con GitHub Pages desde la carpeta `docs` de la rama `main`. No se incluye el historial Git ni los archivos del proyecto Android.

- Instalable: [RouteViajero v9.76.0 para Android 8.0 o posterior](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.76.0.apk).
- Instrucciones e integridad: [página de descarga](https://memory1983.github.io/routeviajero-android/).
- SHA-256: `D93E9B3F7C161CA11AEF9DF60B85C3B9B431D272D6918A02434089F1F443F2A2`.
- Recuperación: [RouteViajero v9.75.0](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.75.0.apk).

Versión de pruebas `9.76.0` (`versionCode` 85). Se publica como último APK y se conserva la versión anterior 9.75.0 para recuperación; ambas comparten firma y aplicación, por lo que actualizar conserva los viajes.

Novedades principales de la v9.76.0: las ciudades externas como Venecia aprovechan también la etiqueta `wikidata` de OSM para consultar en lote la imagen principal (P18) y obtener de Wikimedia Commons la miniatura, autor, licencia libre y fuente, con caché por ciudad. Validado con 525 pruebas JVM (`OsmPhotoResolverTest` +1) y en emulador API 36: actualización desde 9.75.0 conservando 12 filas de viaje (incluidos borradores), 4 gastos y Room v17. Se mantienen las mejoras anteriores: fotos libres de Wikipedia/Wikimedia Commons para ciudades externas con caché, etiquetas `wikipedia` de OSM en lote y búsqueda por nombre, preparación sin conexión con todas las fotos empaquetadas, último viaje abierto recordado entre reinicios, París, Roma, Lisboa, Madrid y Washington en el catálogo local con fotos verificadas empaquetadas, estilo del mapa según la paleta de la app, búsqueda local de ciudades por nombre, país o clave interna, diálogos largos del itinerario desplazables, cabecera del día legible con fuentes grandes, aviso «Sin hueco suficiente» sin restaurantes ni identificadores internos, puntos suspensivos en títulos y textos largos, Hoy e Itinerario sin parpadeo inicial, destinos consecutivos sin solape, itinerario compartido, archivado y restaurado, renombrado, reordenación de visitas, ritmo por día, notas personales, duraciones personalizadas, bloques de compras y tiempo libre, resumen de gastos, divisas con Room v17, radar «Cerca de ti» y el resto de mejoras anteriores.

Es una compilación release con la firma de depuración que usa el proyecto actualmente. No es una publicación de Google Play.

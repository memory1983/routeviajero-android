# RouteViajero · Descarga de prueba

Repositorio público **solo para distribuir el APK** de RouteViajero. El código fuente permanece en un repositorio privado.

La página se publica con GitHub Pages desde la carpeta `docs` de la rama `main`. No se incluye el historial Git ni los archivos del proyecto Android.

- Instalable: [RouteViajero v9.57.0 para Android 8.0 o posterior](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.57.0.apk).
- Instrucciones e integridad: [página de descarga](https://memory1983.github.io/routeviajero-android/).
- SHA-256: `3225E616C44C1A5209039960F8156A220530C90404FA4DB1C7AFB171BEAAA9D9`.
- Recuperación: [RouteViajero v9.56.0](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.56.0.apk).

Versión de pruebas `9.57.0` (`versionCode` 66). Se publica como último APK y se conserva la versión anterior 9.56.0 para recuperación; ambas comparten firma y aplicación, por lo que actualizar conserva los viajes.

Novedades principales de la v9.57.0: las tarjetas de Madrid y Washington D. C. incorporan fotografías verificadas de Wikimedia Commons: los 22 lugares nuevos y 6 restaurantes (Sobrino de Botín, Mercado de San Miguel, Casa Lucio, Chocolatería San Ginés, Ben's Chili Bowl y Old Ebbitt Grill), con autor, licencia libre, URL de licencia y origen Commons. Los locales sin foto autorizada mantienen el marcador honesto para no inventar imágenes. Validado con 504 pruebas JVM (nueva comprobación en `CatalogIntegrityTest` sobre fotos, autores, licencias y fuentes) y en emulador API 36 se comprobó la actualización desde 9.56.0 conservando 7 viajes, 4 gastos y Room v17; el emulador no resuelve DNS para `upload.wikimedia.org`, por lo que la carga visual no se pudo comprobar allí. Se mantienen las mejoras anteriores: catálogo local de Florencia, Oporto, Madrid y Washington D. C., cuatro viajes de ejemplo, búsqueda local inmediata, itinerario compartido con duraciones y precios, archivar y restaurar viajes, renombrar viaje, reordenación de visitas del mismo día al reorganizar varios días, confirmación antes de eliminar una parada, ritmo por día editable, notas personales, duraciones personalizadas 5-720 min, añadir lugares guardados a un día concreto, bloques de compras y tiempo libre editables, llegada y salida, selección acotada, fin de jornada unificado, resumen de gastos, gastos en otras divisas con Room v17, or-opt, vistas previas de Hoy, rotaciones de tres días, radar «Cerca de ti» y el resto de mejoras anteriores.

Es una compilación release con la firma de depuración que usa el proyecto actualmente. No es una publicación de Google Play.

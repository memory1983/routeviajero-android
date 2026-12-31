# RouteViajero · Descarga de prueba

Repositorio público **solo para distribuir el APK** de RouteViajero. El código fuente permanece en un repositorio privado.

La página se publica con GitHub Pages desde la carpeta `docs` de la rama `main`. No se incluye el historial Git ni los archivos del proyecto Android.

- Instalable: [RouteViajero v9.56.0 para Android 8.0 o posterior](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.56.0.apk).
- Instrucciones e integridad: [página de descarga](https://memory1983.github.io/routeviajero-android/).
- SHA-256: `E65925812547D76639FEF5C822D5FB40728F88A3E2A1CC58AD5E5E85D3DE6138`.
- Recuperación: [RouteViajero v9.55.0](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.55.0.apk).

Versión de pruebas `9.56.0` (`versionCode` 65). Se publica como último APK y se conserva la versión anterior 9.55.0 para recuperación; ambas comparten firma y aplicación, por lo que actualizar conserva los viajes.

Novedades principales de la v9.56.0: el catálogo local incorpora Madrid (11 lugares y 5 restaurantes) y Washington D. C. (11 lugares y 5 restaurantes) además de Florencia y Oporto; «Cargar viajes de ejemplo» crea cuatro viajes, uno por ciudad, con su zona horaria y catálogo local. La búsqueda de ciudades conocidas responde al instante sin esperar a la red y las desconocidas siguen consultando el proveedor en línea. Los datos nuevos son reales y se identifican como catálogo de demostración; precios y horarios sin confirmar no se inventan y no se añadieron fotos sin licencia verificada. Validado con pruebas JVM (503 en total; `CatalogIntegrityTest`, `OtherCitiesScenarioTest`, `SampleTripsTest`, `HybridCatalogTest`) y en emulador API 36: actualización desde 9.55.0 conservando 7 viajes, 4 gastos y Room v17; el asistente mostró Madrid y Washington D. C. al buscar y permitió añadir ambos destinos. Se mantienen las mejoras anteriores: itinerario compartido con duraciones y precios, archivar y restaurar viajes, renombrar viaje, reordenación de visitas del mismo día al reorganizar varios días, confirmación antes de eliminar una parada, ritmo por día editable, notas personales en paradas, duraciones personalizadas 5-720 min, añadir lugares guardados a un día concreto, bloques de compras y tiempo libre editables, llegada y salida en viajes de un solo día, selección de lugares acotada por duración, fin de jornada unificado, resumen de gastos, gastos en otras divisas con Room v17, or-opt, vistas previas de Hoy, rotaciones de tres días, radar «Cerca de ti» y el resto de mejoras anteriores.

Es una compilación release con la firma de depuración que usa el proyecto actualmente. No es una publicación de Google Play.

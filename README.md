# RouteViajero · Descarga de prueba

Repositorio público **solo para distribuir el APK** de RouteViajero. El código fuente permanece en un repositorio privado.

La página se publica con GitHub Pages desde la carpeta `docs` de la rama `main`. No se incluye el historial Git ni los archivos del proyecto Android.

- Instalable: [RouteViajero v9.61.0 para Android 8.0 o posterior](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.61.0.apk).
- Instrucciones e integridad: [página de descarga](https://memory1983.github.io/routeviajero-android/).
- SHA-256: `A289DB28FE39DDEB62B379B8B2353642B2270F22D572039E41870F378CCF6DC0`.
- Recuperación: [RouteViajero v9.60.0](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.60.0.apk).

Versión de pruebas `9.61.0` (`versionCode` 70). Se publica como último APK y se conserva la versión anterior 9.60.0 para recuperación; ambas comparten firma y aplicación, por lo que actualizar conserva los viajes.

Novedades principales de la v9.61.0: al abrir Itinerario se carga el plan guardado de forma síncrona antes de observar Room, evitando el parpadeo de «Todavía no hay itinerario» cuando el viaje ya tiene plan; `applyDays` centraliza la aplicación de días, marcadores, trazados y selección. Validado con 508 pruebas JVM (`MapDragOrderTest` +1) y en emulador API 36: actualización desde 9.60.0 conservando 7 viajes, 4 gastos y Room v17; al abrir «Florencia en primavera» no apareció la pantalla vacía y el plan de 5 días quedó disponible. Se mantienen las mejoras anteriores: destinos consecutivos sin solape, añadir viajes de ejemplo que falten, fotos empaquetadas de Madrid y Washington, catálogo local de cuatro ciudades, búsqueda local inmediata, fotos verificadas de Wikimedia Commons, itinerario compartido con duraciones y precios, archivar y restaurar viajes, renombrar viaje, reordenación de visitas del mismo día al reorganizar varios días, confirmación antes de eliminar una parada, ritmo por día editable, notas personales, duraciones personalizadas 5-720 min, añadir lugares guardados a un día concreto, bloques de compras y tiempo libre editables, llegada y salida, selección acotada, fin de jornada unificado, resumen de gastos, gastos en otras divisas con Room v17, or-opt, vistas previas de Hoy, rotaciones de tres días, radar «Cerca de ti» y el resto de mejoras anteriores.

Es una compilación release con la firma de depuración que usa el proyecto actualmente. No es una publicación de Google Play.

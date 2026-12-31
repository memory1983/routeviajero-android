# RouteViajero · Descarga de prueba

Repositorio público **solo para distribuir el APK** de RouteViajero. El código fuente permanece en un repositorio privado.

La página se publica con GitHub Pages desde la carpeta `docs` de la rama `main`. No se incluye el historial Git ni los archivos del proyecto Android.

- Instalable: [RouteViajero v9.60.0 para Android 8.0 o posterior](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.60.0.apk).
- Instrucciones e integridad: [página de descarga](https://memory1983.github.io/routeviajero-android/).
- SHA-256: `6ACAF5F79B1C107D7853E864F85CD85106A0CC2E3DBC500A1D06C33E13119596`.
- Recuperación: [RouteViajero v9.59.0](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.59.0.apk).

Versión de pruebas `9.60.0` (`versionCode` 69). Se publica como último APK y se conserva la versión anterior 9.59.0 para recuperación; ambas comparten firma y aplicación, por lo que actualizar conserva los viajes.

Novedades principales de la v9.60.0: al añadir un segundo destino en el asistente, su fecha de inicio por defecto es el día siguiente al fin de la estancia anterior (calculada desde la fecha de salida más lejana), evitando el solape que impedía crear viajes como Madrid + Washington D. C. sin editar fechas; la misma regla se aplica al alta manual. Validado con 507 pruebas JVM (`WizardStepsTest` +1) y en emulador API 36: actualización desde 9.59.0 conservando 7 viajes, 4 gastos y Room v17; Madrid (27–30 ene) y Washington D. C. (31 ene–3 feb) quedaron consecutivos sin aviso de solape. Se mantienen las mejoras anteriores: añadir viajes de ejemplo que falten, fotos empaquetadas de Madrid y Washington, catálogo local de cuatro ciudades, búsqueda local inmediata, fotos verificadas de Wikimedia Commons, itinerario compartido con duraciones y precios, archivar y restaurar viajes, renombrar viaje, reordenación de visitas del mismo día al reorganizar varios días, confirmación antes de eliminar una parada, ritmo por día editable, notas personales, duraciones personalizadas 5-720 min, añadir lugares guardados a un día concreto, bloques de compras y tiempo libre editables, llegada y salida, selección acotada, fin de jornada unificado, resumen de gastos, gastos en otras divisas con Room v17, or-opt, vistas previas de Hoy, rotaciones de tres días, radar «Cerca de ti» y el resto de mejoras anteriores.

Es una compilación release con la firma de depuración que usa el proyecto actualmente. No es una publicación de Google Play.

# RouteViajero · Descarga de prueba

Repositorio público **solo para distribuir el APK** de RouteViajero. El código fuente permanece en un repositorio privado.

La página se publica con GitHub Pages desde la carpeta `docs` de la rama `main`. No se incluye el historial Git ni los archivos del proyecto Android.

- Instalable: [RouteViajero v9.53.0 para Android 8.0 o posterior](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.53.0.apk).
- Instrucciones e integridad: [página de descarga](https://memory1983.github.io/routeviajero-android/).
- SHA-256: `950E2898439FF9C37289595FB5746E31620B131754809AC4BC0A2B90A3C41F2C`.
- Recuperación: [RouteViajero v9.52.0](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.52.0.apk).

Versión de pruebas `9.53.0` (`versionCode` 62). Se publica como último APK y se conserva la versión anterior 9.52.0 para recuperación; ambas comparten firma y aplicación, por lo que actualizar conserva los viajes.

Novedades principales de la v9.53.0: desde el menú de cada tarjeta de «Tus viajes» se puede elegir «Renombrar viaje». El nombre se recorta y se limita a 80 caracteres; un nombre vacío se rechaza con un aviso sin modificar la base. Solo cambian el nombre y la fecha de modificación del viaje: destinos, preferencias, itinerario y decisiones guardadas se conservan. Validado con pruebas JVM/Robolectric (`TripRenameTest`, 3 pruebas) y en emulador API 36 se comprobó la actualización desde 9.52.0 conservando 7 viajes, 4 gastos y Room v17, y el renombrado real de «Florencia en primavera» a «Florencia de arte» reflejado en la tarjeta y en Room. Se mantienen las mejoras anteriores: reordenación de visitas del mismo día al reorganizar varios días, confirmación antes de eliminar una parada, ritmo por día editable, notas personales en paradas, duraciones personalizadas 5-720 min, añadir lugares guardados a un día concreto, bloques de compras y tiempo libre editables, llegada y salida en viajes de un solo día, selección de lugares acotada por duración, fin de jornada unificado, resumen de gastos, gastos en otras divisas con Room v17, or-opt, vistas previas de Hoy, rotaciones de tres días, radar «Cerca de ti» y el resto de mejoras anteriores.

Es una compilación release con la firma de depuración que usa el proyecto actualmente. No es una publicación de Google Play.

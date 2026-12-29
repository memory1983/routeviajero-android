# RouteViajero · Descarga de prueba

Repositorio público **solo para distribuir el APK** de RouteViajero. El código fuente permanece en un repositorio privado.

La página se publica con GitHub Pages desde la carpeta `docs` de la rama `main`. No se incluye el historial Git ni los archivos del proyecto Android.

- Instalable: [RouteViajero v9.37.0 para Android 8.0 o posterior](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.37.0.apk).
- Instrucciones e integridad: [página de descarga](https://memory1983.github.io/routeviajero-android/).
- SHA-256: `0A7F6BFA5EEEE1B556CBEA789BA22D7C440F42656C08F445EE86D06C6F33B902`.
- Recuperación: [RouteViajero v9.36.0](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.36.0.apk).

Versión de pruebas `9.37.0` (`versionCode` 46). Se publica como último APK y se conserva la versión anterior 9.36.0 para recuperación; ambas comparten firma y aplicación, por lo que actualizar conserva los viajes.

Novedades principales de la v9.37.0: optimización aproximada de jornadas con más de diez paradas movibles mediante or-opt después de 2-opt, que desatasca óptimos locales sin empeorar nunca el orden recibido. Se mantienen el desglose diario por categoría en gastos, el cambio de fecha de gastos con calendario, las categorías de gastos con Room v16, las vistas previas de Hoy sin espera de red, el bloque de compras en el itinerario generado, las rotaciones de tres días al generar, los bloques de compras y tiempo libre por día, las fotos de restaurante en comidas, el radar «Cerca de ti», «Reservas fijas» con solo reservas reales, la creación y borrado atómicos del borrador, el ritmo por día con Room v14, el límite de presupuesto editable, los gastos reales con aviso sin bloquear, la zona horaria del destino en Hoy, el historial de visitas, la optimización exacta por bloques, los días de descanso, el borrador completo, la movilidad reducida, el horario por día, el detalle de foto, las fotos OSM, las rutas OSRM y la generación automática.

Es una compilación release con la firma de depuración que usa el proyecto actualmente. No es una publicación de Google Play.

# RouteViajero · Descarga de prueba

Repositorio público **solo para distribuir el APK** de RouteViajero. El código fuente permanece en un repositorio privado.

La página se publica con GitHub Pages desde la carpeta `docs` de la rama `main`. No se incluye el historial Git ni los archivos del proyecto Android.

- Instalable: [RouteViajero v9.41.0 para Android 8.0 o posterior](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.41.0.apk).
- Instrucciones e integridad: [página de descarga](https://memory1983.github.io/routeviajero-android/).
- SHA-256: `9950465189DF7C08A147048AA0D1290625174B24F4055804AABB6FC598190FF0`.
- Recuperación: [RouteViajero v9.40.0](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.40.0.apk).

Versión de pruebas `9.41.0` (`versionCode` 50). Se publica como último APK y se conserva la versión anterior 9.40.0 para recuperación; ambas comparten firma y aplicación, por lo que actualizar conserva los viajes.

Novedades principales de la v9.41.0: corrección de la disponibilidad de los días de llegada y salida al editar, regenerar y replanificar. La hora de llegada del destino acota el inicio y la hora de salida acota el fin con la misma prioridad que el planificador; antes esas rutas podían programar paradas antes de la llegada o después de la salida. Validado en emulador el diálogo de grupos de marcadores («+2» → «2 lugares en este punto»). Se mantienen el fin de jornada unificado con el ritmo por fecha, el resumen de gastos del viaje por divisa y categoría, los gastos en otras divisas con Room v17, el or-opt tras 2-opt en bloques grandes, el desglose diario por categoría, el cambio de fecha de gastos con calendario, las vistas previas de Hoy sin espera de red, el bloque de compras en el itinerario generado, las rotaciones de tres días al generar, los bloques de compras y tiempo libre por día, las fotos de restaurante en comidas, el radar «Cerca de ti», «Reservas fijas» con solo reservas reales, la creación y borrado atómicos del borrador, el ritmo por día con Room v14, el límite de presupuesto editable, la zona horaria del destino en Hoy, el historial de visitas, la optimización exacta por bloques, los días de descanso, la movilidad reducida, el detalle de foto, las fotos OSM y la generación automática.

Es una compilación release con la firma de depuración que usa el proyecto actualmente. No es una publicación de Google Play.

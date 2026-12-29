# RouteViajero · Descarga de prueba

Repositorio público **solo para distribuir el APK** de RouteViajero. El código fuente permanece en un repositorio privado.

La página se publica con GitHub Pages desde la carpeta `docs` de la rama `main`. No se incluye el historial Git ni los archivos del proyecto Android.

- Instalable: [RouteViajero v9.30.0 para Android 8.0 o posterior](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.30.0.apk).
- Instrucciones e integridad: [página de descarga](https://memory1983.github.io/routeviajero-android/).
- SHA-256: `0C5350A1DD45CAE9CAAE51AA704CB6DAA8C1E49FFA39EABB8103A86661574FC8`.
- Recuperación: [RouteViajero v9.29.0](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.29.0.apk).

Versión de pruebas `9.30.0` (`versionCode` 39). Se publica como último APK y se conserva la versión anterior 9.29.0 para recuperación; ambas comparten firma y aplicación, por lo que actualizar conserva los viajes.

Novedades principales de la v9.30.0: bloques de compras o tiempo libre por día en el asistente (1, 2 o 3 horas), persistidos con Room v15 mediante migración no destructiva; el planificador reserva el bloque al final de la jornada y coloca las visitas antes sin solaparlo, con aviso si coincide con una reserva fija. Se mantienen las fotos de restaurante en comidas, el radar «Cerca de ti», «Reservas fijas» con solo reservas reales, la rotación de tres días al reorganizar, la creación y borrado atómicos del borrador, el ritmo por día con Room v14, el límite de presupuesto editable, los gastos reales con aviso sin bloquear, Room v13 con gastos, la zona horaria del destino en Hoy, el historial de visitas, la optimización exacta por bloques, los días de descanso, el borrador completo, la movilidad reducida, el horario por día, el detalle de foto, las fotos OSM, las rutas OSRM y la generación automática.

Es una compilación release con la firma de depuración que usa el proyecto actualmente. No es una publicación de Google Play.

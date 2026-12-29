# RouteViajero · Descarga de prueba

Repositorio público **solo para distribuir el APK** de RouteViajero. El código fuente permanece en un repositorio privado.

La página se publica con GitHub Pages desde la carpeta `docs` de la rama `main`. No se incluye el historial Git ni los archivos del proyecto Android.

- Instalable: [RouteViajero v9.25.0 para Android 8.0 o posterior](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.25.0.apk).
- Instrucciones e integridad: [página de descarga](https://memory1983.github.io/routeviajero-android/).
- SHA-256: `DD071EE790B93257567492CFA4196C2F469207951B951306EF4C18C1DD3580CD`.

Versión de pruebas `9.25.0` (`versionCode` 34). Es el único APK publicado en este repositorio y se actualiza sobre versiones anteriores con la misma firma.

Novedades principales de la v9.25.0: al crear el viaje, el viaje/destinos y el borrado del borrador se guardan en una única transacción Room y se cancela el guardado con retardo pendiente, de modo que ya no queda ni se recrea un aviso «Tienes un viaje sin terminar» tras confirmar. Se mantienen el ritmo por día con Room v14, el límite de presupuesto editable, la reanudación real del borrador, la creación única protegida, los gastos reales con su aviso sin bloquear, Room v13 con gastos, el intercambio de visitas entre días, la zona horaria del destino en Hoy, el historial de visitas, la explicación del día de descanso y la próxima jornada, la optimización exacta por bloques, los días de descanso, el borrador completo, la movilidad reducida, el horario por día, el detalle de foto, las fotos OSM, las rutas OSRM y la generación automática.

Es una compilación release con la firma de depuración que usa el proyecto actualmente. No es una publicación de Google Play.

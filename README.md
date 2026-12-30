# RouteViajero · Descarga de prueba

Repositorio público **solo para distribuir el APK** de RouteViajero. El código fuente permanece en un repositorio privado.

La página se publica con GitHub Pages desde la carpeta `docs` de la rama `main`. No se incluye el historial Git ni los archivos del proyecto Android.

- Instalable: [RouteViajero v9.38.0 para Android 8.0 o posterior](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.38.0.apk).
- Instrucciones e integridad: [página de descarga](https://memory1983.github.io/routeviajero-android/).
- SHA-256: `70DCB41A137291965BF5B3CEE9A3DDA984A522EC847C5AB61DFF22E2840E865F`.
- Recuperación: [RouteViajero v9.37.0](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.37.0.apk).

Versión de pruebas `9.38.0` (`versionCode` 47). Se publica como último APK y se conserva la versión anterior 9.37.0 para recuperación; ambas comparten firma y aplicación, por lo que actualizar conserva los viajes.

Novedades principales de la v9.38.0: gastos reales con divisa por gasto (EUR, USD, GBP, CHF, PLN, CZK, SEK, NOK y DKK) con Room v17. Solo los gastos en euros cuentan para el total y el límite diario en euros; las demás divisas se muestran aparte, sin convertir ni inventar tipos de cambio, y el desglose por categoría separa cada divisa en su propia línea. Se mantienen el or-opt tras 2-opt en bloques grandes, el desglose diario por categoría, el cambio de fecha de gastos con calendario, las categorías de gastos, las vistas previas de Hoy sin espera de red, el bloque de compras en el itinerario generado, las rotaciones de tres días al generar, los bloques de compras y tiempo libre por día, las fotos de restaurante en comidas, el radar «Cerca de ti», «Reservas fijas» con solo reservas reales, la creación y borrado atómicos del borrador, el ritmo por día con Room v14, el límite de presupuesto editable, la zona horaria del destino en Hoy, el historial de visitas, la optimización exacta por bloques, los días de descanso, la movilidad reducida, el detalle de foto, las fotos OSM y la generación automática.

Es una compilación release con la firma de depuración que usa el proyecto actualmente. No es una publicación de Google Play.

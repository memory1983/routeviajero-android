# RouteViajero · Descarga de prueba

Repositorio público **solo para distribuir el APK** de RouteViajero. El código fuente permanece en un repositorio privado.

La página se publica con GitHub Pages desde la carpeta `docs` de la rama `main`. No se incluye el historial Git ni los archivos del proyecto Android.

- Instalable: [RouteViajero v9.44.0 para Android 8.0 o posterior](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.44.0.apk).
- Instrucciones e integridad: [página de descarga](https://memory1983.github.io/routeviajero-android/).
- SHA-256: `2C234C8EAD632A8D64F7610A8D3B3E3D395D4FDCFCF8C56B63380C75CAB0635E`.
- Recuperación: [RouteViajero v9.43.0](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.43.0.apk).

Versión de pruebas `9.44.0` (`versionCode` 53). Se publica como último APK y se conserva la versión anterior 9.43.0 para recuperación; ambas comparten firma y aplicación, por lo que actualizar conserva los viajes.

Novedades principales de la v9.44.0: un viaje de un solo día respeta también la hora de llegada y salida configuradas en el destino. Antes la llegada y la salida solo se aplicaban a días de tipo Llegada/Salida; un viaje de un día tiene tipo Visitas y el planificador (y la edición/replanificación) ignoraban esas horas. Ahora se asocian a la primera y última fecha del destino, de modo que un viaje de hoy con llegada a las 11:00 y salida a las 13:00 solo programa visitas dentro de esa ventana. Se mantienen la selección de lugares de Descubrir acotada por duración del viaje (12 lugares para un día en Pisa en vez de 82), el horario real de restaurantes al editar y replanificar, la llegada y salida del destino, el fin de jornada unificado con el ritmo por fecha, el resumen de gastos del viaje, los gastos en otras divisas con Room v17, el or-opt, el desglose por categoría, el cambio de fecha, las categorías, las vistas previas de Hoy, los bloques de compras, las rotaciones de tres días, el radar «Cerca de ti», la optimización y el resto de mejoras anteriores.

Es una compilación release con la firma de depuración que usa el proyecto actualmente. No es una publicación de Google Play.

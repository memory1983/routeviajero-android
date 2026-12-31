# RouteViajero · Descarga de prueba

Repositorio público **solo para distribuir el APK** de RouteViajero. El código fuente permanece en un repositorio privado.

La página se publica con GitHub Pages desde la carpeta `docs` de la rama `main`. No se incluye el historial Git ni los archivos del proyecto Android.

- Instalable: [RouteViajero v9.52.0 para Android 8.0 o posterior](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.52.0.apk).
- Instrucciones e integridad: [página de descarga](https://memory1983.github.io/routeviajero-android/).
- SHA-256: `BC23F3CA4F14CD2A059D826A8D64B3C049D5C310A414BF4951C0F9FC86019D62`.
- Recuperación: [RouteViajero v9.51.0](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.51.0.apk).

Versión de pruebas `9.52.0` (`versionCode` 61). Se publica como último APK y se conserva la versión anterior 9.51.0 para recuperación; ambas comparten firma y aplicación, por lo que actualizar conserva los viajes.

Novedades principales de la v9.52.0: al reorganizar varios días desde Hoy, `MultiDayReplanner` también puede reordenar las visitas pendientes y flexibles de un mismo día con `LocalRouteOptimizer` (óptimo exacto en bloques de hasta 10 paradas y 2-opt/or-opt en bloques mayores) si con ello reduce estrictamente el traslado total y el reloj real del día sigue siendo viable. El reordenamiento compite por puntuación con las reubicaciones entre días y respeta completadas, reservas fijas, comidas, aperturas, ventanas y límite de caminata; la vista previa y la aplicación atómica con deshacer siguen siendo las mismas. Validado con pruebas JVM (`MultiDayReplannerTest` +1) y en emulador se comprobó la actualización desde 9.51.0 conservando 7 viajes, 4 gastos, Room v17, `dayPaces` y `dayLeisure`; con los datos demo actuales «Reorganizar varios días» mantiene el aviso honesto de que no hay una reorganización segura. Se mantienen las mejoras anteriores: confirmación antes de eliminar una parada, ritmo por día editable, notas personales en paradas, duraciones personalizadas 5–720 min, añadir lugares guardados a un día concreto, bloques de compras y tiempo libre editables, llegada y salida en viajes de un solo día, selección de lugares acotada por duración, fin de jornada unificado, resumen de gastos, gastos en otras divisas con Room v17, or-opt, vistas previas de Hoy, rotaciones de tres días, radar «Cerca de ti» y el resto de mejoras anteriores.

Es una compilación release con la firma de depuración que usa el proyecto actualmente. No es una publicación de Google Play.

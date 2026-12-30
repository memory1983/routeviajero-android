# RouteViajero · Descarga de prueba

Repositorio público **solo para distribuir el APK** de RouteViajero. El código fuente permanece en un repositorio privado.

La página se publica con GitHub Pages desde la carpeta `docs` de la rama `main`. No se incluye el historial Git ni los archivos del proyecto Android.

- Instalable: [RouteViajero v9.50.0 para Android 8.0 o posterior](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.50.0.apk).
- Instrucciones e integridad: [página de descarga](https://memory1983.github.io/routeviajero-android/).
- SHA-256: `97F118ED20F4F36E9C006F506C7304575B33F399F4F6B7E605E60E2EE7A99472`.
- Recuperación: [RouteViajero v9.49.0](https://memory1983.github.io/routeviajero-android/downloads/RouteViajero-v9.49.0.apk).

Versión de pruebas `9.50.0` (`versionCode` 59). Se publica como último APK y se conserva la versión anterior 9.49.0 para recuperación; ambas comparten firma y aplicación, por lo que actualizar conserva los viajes.

Novedades principales de la v9.50.0: el menú de cada día del itinerario incluye «Ritmo de este día…» para elegir «Según el viaje», relajado (hasta las 17:30), equilibrado (hasta las 19:00) o intenso (hasta las 20:30) después de crear el viaje. La preferencia se guarda por fecha en el viaje; si el día no tiene ventana propia ni salida del destino, se recalcula su reloj con las mismas reglas del planificador y, si alguna parada deja de caber, se rechaza sin cambiar nada y se explica el motivo. Si el día tiene horario propio o salida del destino, esa hora prevalece y solo se guarda la preferencia. Validado en emulador: en el día 2 (28 dic) el cambio a intenso se rechazó sin modificar el plan porque la comida no cabía antes de la siguiente parada fijada; en el día 4 (30 dic) se guardó intenso con `2026-12-30=intense`, conservando Galería Uffizi (1 h 35 min a las 09:00, con su nota) y el bloque de Compras de las 18:00. Se mantienen las mejoras anteriores: notas personales en paradas, duraciones personalizadas 5–720 min, añadir lugares guardados de Descubrir a un día concreto, bloques de compras y tiempo libre editables, llegada y salida en viajes de un solo día, selección de lugares acotada por duración, fin de jornada unificado, resumen de gastos, gastos en otras divisas con Room v17, or-opt, desglose por categoría, vistas previas de Hoy, rotaciones de tres días, radar «Cerca de ti» y el resto de mejoras anteriores.

Es una compilación release con la firma de depuración que usa el proyecto actualmente. No es una publicación de Google Play.

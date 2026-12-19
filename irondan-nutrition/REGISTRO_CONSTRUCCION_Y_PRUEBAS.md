# Registro de construcción — IronDAN NUTRITION

Fecha de referencia: 18 diciembre 2026.

## Objetivo
Aplicación Android nativa instalable de forma independiente de la antigua. El usuario quiere evitar actualizar la app anterior y mantener un procedimiento reproducible para futuras aplicaciones.

## Identidad Android
- Ruta: `irondan-nutrition/`
- Namespace de código: `cl.irondan.nutrition`
- **applicationId nuevo:** `cl.irondan.nutrition.nueva`
- Archivo: `irondan-nutrition/app/build.gradle`
- El applicationId determina la identidad de instalación; cambiar solo el nombre visible NO crea una app nueva.
- Si en el futuro se desea actualizar ESTA nueva app sin perder datos, conservar exactamente su applicationId, incrementar versionCode y firmar con clave compatible. Para instalar una app completamente separada, usar otro applicationId.
- El APK de depuración generado por GitHub Actions está firmado con una clave debug del entorno; NO asumir compatibilidad de firma entre compilaciones. Para actualizaciones fiables a largo plazo, definir y proteger una clave de firma estable.

## Arquitectura de esta prueba
- Android Java Activity: `app/src/main/java/cl/irondan/nutrition/MainActivity.java`.
- Interfaz offline HTML/CSS/JS: `app/src/main/assets/index.html`, WebView con JavaScript y almacenamiento DOM habilitados.
- Registros locales en localStorage bajo clave `irondan-v3`. Los registros no se sincronizan, exportan ni respaldan todavía.
- Objetivos iniciales orientativos 1500 kcal / 130 g proteína, editables.
- Pantallas: Hoy, Compras, Historial, Progreso, Ajustes.
- Menús sugeridos por seis momentos, confirmación de consumo, cambios de alimento/cantidad, extras.
- Compras y existencias desde una lista única, cantidades editables; stock manual.
- Calendario por día con consumos reales, borrado de entradas y medidas opcionales.
- Iconos de alimentos son emojis, NO fotografías. Alimentos nuevos reciben icono genérico.
- No declarar la prueba clínicamente validada ni los menús como dieta individual prescrita.

## Construcción reproducible
1. Subir cambios al repositorio `Dacaram/feria-cientifica-2026`, ruta `irondan-nutrition/`.
2. Workflow `.github/workflows/irondan-nutrition.yml`, ejecución automática por push o manual.
3. Runner Ubuntu con Java 17 (Temurin), Gradle 8.10.2 y Android SDK preinstalado.
4. Compilar desde `irondan-nutrition` con `gradle --no-daemon assembleDebug`.
5. NO añadir `android-actions/setup-android@v3`: en este runner falló por herramientas sdkmanager obsoletas.
6. APK generado en `irondan-nutrition/app/build/outputs/apk/debug/app-debug.apk`.
7. GitHub Actions publica artefacto `IronDAN-Nutrition-APK` (ZIP que contiene el APK).
8. Verificar que el workflow del commit exacto finalice en **success**. Descargar artefacto, extraer el APK, inspeccionar manifiesto/identificador, abrir la app en un teléfono real y probar cada flujo antes de calificarla como validada.

## Compilación independiente comprobada
- Commit del cambio de applicationId: `3f80bdd2d73695f48f1953298e2688a395852979`.
- Workflow exitoso: `50421047974`.
- Artefacto GitHub: `17280404276` (`IronDAN-Nutrition-APK`).
- Compilación: **exitosa**. Instalación y prueba funcional en Motorola: **pendientes**.

## Pruebas obligatorias de aceptación
1. Instalación como app independiente, incluso si la anterior sigue instalada.
2. Arranque sin pantalla en blanco ni cierre inesperado.
3. Las seis comidas abren y muestran alimentos/gramos/macros.
4. Cambiar un alimento y cantidad, confirmar consumo; verificar balance.
5. Agregar extra y comprobar que suma correctamente.
6. Cerrar y abrir: datos persisten.
7. Compras: marcar, editar cantidad y registrar stock; no sumar automáticamente al marcar.
8. Historial: fecha correcta, calendario alineado, registros reales, borrar y recalcular.
9. Progreso: promedios basados en días registrados, sin inventar días.
10. Diseño legible en Motorola, controles táctiles grandes y estados distinguibles sin depender solo del color.

## Límites actuales y trabajo pendiente
- Plan de 14 días y lista de supermercado son ORIENTATIVOS y todavía no están matemáticamente sincronizados; no afirmar que son una compra exacta derivada del menú.
- No hay descuento automático de inventario al consumir; stock se introduce manualmente.
- Sustitución permite elegir y ajustar gramos, pero no optimiza automáticamente equivalencia de calorías/proteínas.
- El catálogo usa estimaciones genéricas; faltan fichas verificadas de marcas, unidades, pesos crudo/cocido y envases escurridos.
- No hay exportación/restauración de datos.
- No hay prueba automatizada de UI ni de instalación real.
- Evitar decir que una app está completamente probada solo porque Gradle compiló.

## Reglas para futuras apps
- Especificar applicationId, nombre, icono, versionCode, minSdk y política de datos ANTES de construir.
- Construir una versión pequeña, instalable y verificable.
- Registrar commit, workflow, artefacto y resultado de pruebas.
- Mantener notas de errores reales y su solución.
- No prometer enlaces sandbox sin comprobar el archivo en el contenedor.
- Si el usuario pide app NUEVA, usar applicationId distinto; si pide ACTUALIZACIÓN, conservar el applicationId y la firma.

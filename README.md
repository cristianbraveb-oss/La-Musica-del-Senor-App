# Compilar «La Música del Señor» para Android

Este repositorio contiene la configuración de GitHub Actions que genera un **APK de prueba** a partir del ZIP ya preparado.

## Antes de subir contenidos

Este repositorio debe estar configurado como **Private**, porque el ZIP contiene la web completa y sus recursos. Comprueba el estado en Settings → General → Change repository visibility. No añadas claves, números de Bizum ni información privada.

## Generar el APK

1. Descargar el ZIP `La_Musica_del_Senor_Proyecto_Para_Compilar_APK.zip` desde el chat de ChatGPT donde se preparó.
2. En la raíz del repositorio, pulsar **Add file → Upload files**. Subir el ZIP **sin descomprimir y sin cambiar su nombre**.
3. Confirmar con **Commit changes**. Se iniciará el flujo «Compilar APK - La Musica del Senor» en **Actions**.
4. Si el trabajo termina correctamente, entrar en su ejecución y descargar el artefacto `La_Musica_del_Senor_APK`, que contiene `app-debug.apk`.

Si Actions no se inicia automáticamente, en la pestaña **Actions** seleccionar el flujo y pulsar **Run workflow**.

El APK es de prueba, no una versión de distribución pública firmada con una clave propia. La instalación como PWA en ordenador requiere publicar `web/dist` en HTTPS por separado.

# Pixel Modes — web oficial

Web estática, en español, sin compilación, dependencias externas, analítica ni servidor propio. La demostración del teléfono es una recreación interactiva, no una captura de la app. El contenido describe Pixel Modes 1.2.0 Glass.

## 1. Vista previa

Abre `index.html` en tu navegador. Prueba los botones Personal, Trabajo y Relax. El formulario puede preparar y copiar borradores, pero no publica nada sin un repositorio configurado.

## 2. Publicación gratuita en GitHub Pages

1. Crea un repositorio **público** llamado `pixel-modes` en tu cuenta de GitHub. Este repositorio será solo para la web y la distribución de la APK; no necesitas subir el código Kotlin ni hacer público el proyecto Android.
2. Sube `index.html`, `favicon.svg`, `.nojekyll` (opcional si la interfaz no deja subirlo) y este `README.md` a la raíz del repositorio, en la rama `main`.
3. En **Settings → General → Features**, verifica que **Issues** esté habilitado.
4. En **Settings → Pages**, elige **Deploy from a branch**, selecciona `main` y `/ (root)`, y guarda.
5. GitHub mostrará la dirección publicada, normalmente `https://TU-USUARIO.github.io/pixel-modes/`. No se necesita un dominio de pago.

La web detecta automáticamente el propietario y el nombre del repositorio a partir de esa dirección de GitHub Pages. Si empleas un dominio personalizado o una web de usuario, abre `index.html`, localiza `const CONFIG` al final y rellena `repository: 'TU-USUARIO/pixel-modes'`. No se necesita un token de GitHub.

## 3. Activar la descarga

Antes de distribuir, verifica que tu APK **release** está firmada con tu propia clave de producción, no una clave de debug, y comprueba su instalación y las actualizaciones en un dispositivo real. Conserva una copia segura de la clave y no subas el keystore, contraseñas ni `keystore.properties` al repositorio.

1. En GitHub entra en **Releases → Draft a new release**.
2. Crea el tag `v1.2.0`, escribe las notas de versión y adjunta tu APK release firmada, por ejemplo `PixelModes.apk`. No renombres una APK sin firmar pensando que eso la firma.
3. Publica la release. Comprueba que realmente puedes descargarla.
4. En `index.html` cambia la configuración a:

```js
const CONFIG = { repository: '', version: '1.2.0', released: true, assetName: 'PixelModes.apk' };
```

Si prefieres que el botón abra la página de la última release (con notas y archivos), deja `assetName: ''`. Si configuras un nombre de archivo directo, mantenlo igual en las siguientes releases. Si cambias la versión, actualiza también `version`. Guarda los cambios en GitHub. No se incluye una APK nueva en este ZIP; utiliza la release firmada que generes en tu ordenador.

## 4. Buzón de sugerencias

Las sugerencias se reciben en la pestaña **Issues** del mismo repositorio. El visitante escribe un tipo, título y descripción en la web. Al pulsar «Continuar en GitHub», se abre un issue con los datos preparados; deberá iniciar sesión y confirmar allí. No es un buzón anónimo ni privado: avisa de que la información es pública y evita pedir datos personales. No hace falta base de datos, token, API ni plan de pago. Si quieres controlar las propuestas, puedes cerrar issues, agruparlos con etiquetas y moderarlos desde GitHub.

El botón «Copiar borrador» permite guardar el texto manualmente. El sitio no manda ni almacena el contenido de forma automática. Al continuar en GitHub, el contenido se transmite como parámetros de la URL; no se deben incluir datos privados. El alojamiento y los issues están sujetos a la política de privacidad de GitHub. No publiques tu correo personal, edad u otros datos privados en el sitio o los issues.

## 5. Comprobaciones antes de compartir

- Abrir la web publicada en móvil y escritorio.
- Cambiar los tres modos en la demo.
- Confirmar que el botón de descarga abre la release firmada correcta.
- Abrir un borrador de sugerencia en GitHub, comprobarlo y cancelarlo sin publicar; si quieres, crea después un issue de prueba.
- Revisar que la sección de limitaciones se corresponde con el funcionamiento de tu Pixel.
- Sustituir la recreación visual por capturas reales si lo deseas, sin mostrar notificaciones, fotos privadas ni otra información personal.

## Referencias oficiales

- GitHub Pages: https://docs.github.com/es/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- Releases: https://docs.github.com/en/repositories/releasing-projects-on-github/linking-to-releases
- Issues: https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/creating-an-issue

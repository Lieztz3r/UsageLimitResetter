# UsageLimitResetter

**Install the latest version:** [Download UsageLimitResetter](https://github.com/Lieztz3r/UsageLimitResetter/releases/latest)

UsageLimitResetter starts your Claude 5-hour usage window the moment the current one resets, so you don't have to send the first message yourself. The limit is shared by claude.ai, the desktop and mobile apps and Claude Code, so one start covers all of them.

It runs in the background from the moment you sign in to your device. You get a notification when the loop is activated and each time a new window starts, and each device has a settings app.

## Windows

1. Download [UsageLimitResetter-Windows.zip](https://github.com/Lieztz3r/UsageLimitResetter/releases/latest/download/UsageLimitResetter-Windows.zip), extract it and double-click **Install-Windows.cmd**.
   Or paste this into PowerShell: `irm https://github.com/Lieztz3r/UsageLimitResetter/releases/latest/download/install.ps1 | iex`
2. Open **UsageLimitResetter** from the Start menu or the tray icon to see the status and change settings.

## macOS and Linux

1. In a terminal, run: `curl -fsSL https://github.com/Lieztz3r/UsageLimitResetter/releases/latest/download/install.sh | sh`
   Or download [UsageLimitResetter-macOS-Linux.tar.gz](https://github.com/Lieztz3r/UsageLimitResetter/releases/latest/download/UsageLimitResetter-macOS-Linux.tar.gz), extract it and run `sh install.sh`.
2. Open **UsageLimitResetter** from Applications (macOS) or your app menu (Linux), or run `ulr gui`.

The desktop version needs [Claude Code](https://claude.com/claude-code), signed in with a Pro or Max account, and Node.js 18 or later. The installer offers to install both.

## Android

1. On your phone, download [UsageLimitResetter.apk](https://github.com/Lieztz3r/UsageLimitResetter/releases/latest/download/UsageLimitResetter.apk) and open it. If Android asks, allow your browser to install apps.
2. In the app, choose **Auto** or **Notify** and sign in to claude.ai once. Use **Continue with email**, because Google sign-in does not work inside apps.
3. For on-time starts, allow **exact alarms** and turn off **battery optimization** when the app asks.

Requires Android 8.0 (Android 26) or later.

## Browser extension (optional)

- **Chrome, Edge, Brave:** download [UsageLimitResetter-Chromium-Extension.zip](https://github.com/Lieztz3r/UsageLimitResetter/releases/latest/download/UsageLimitResetter-Chromium-Extension.zip) and extract it. Open `chrome://extensions`, turn on **Developer mode**, click **Load unpacked** and select the folder.
- **Firefox:** download [UsageLimitResetter-Firefox-Extension.zip](https://github.com/Lieztz3r/UsageLimitResetter/releases/latest/download/UsageLimitResetter-Firefox-Extension.zip). Open `about:debugging`, choose **This Firefox**, click **Load Temporary Add-on** and pick the zip.

## How it starts a window

- **Windows, macOS and Linux:** it reads the exact reset time from Anthropic's usage API with your own Claude Code sign-in. 45 seconds after the reset, it sends `.` through Claude Code's official headless mode (`claude -p`, on Haiku: about 600 input tokens and 3 output tokens).
- **Android and the extension's Auto mode:** they send `.` from claude.ai in a hidden incognito chat. Anthropic's consumer terms restrict automated access to claude.ai, so use Auto mode at your own discretion. **Notify** mode never sends anything by itself.
- **Modes:** in every app you can choose **Auto**, **Notify** or **Paused**, set the message, the wait after the reset and optional active hours, and choose which notifications you get.

## Verify your download

`latest.json` and `SHA256SUMS.txt` in each release list the SHA-256 of every file.

The APK is signed with the project key. Its certificate SHA-256 is `717acd12b5b329256dd858374767416e21b7841c213ad416e57c1fda527b80a2`.

**Use only files attached to this repository's releases.**

## Privacy

There are no accounts, analytics, tracking or third-party servers. The desktop app talks only to Anthropic, through your own Claude Code sign-in. Its settings window is a local page on `127.0.0.1`, protected by a random key. The Android app and the extension talk only to claude.ai. Read the [full privacy policy](PRIVACY.md).

This repository holds this page and the privacy policy. The releases contain the ready-to-install apps. The desktop app and the extension are included as readable JavaScript under the MIT license.

---

# UsageLimitResetter (español)

**Instala la última versión:** [Descargar UsageLimitResetter](https://github.com/Lieztz3r/UsageLimitResetter/releases/latest)

UsageLimitResetter inicia tu ventana de uso de 5 horas de Claude en cuanto la actual se reinicia, así no tienes que enviar tú el primer mensaje. El límite lo comparten claude.ai, las apps de escritorio y móvil y Claude Code, así que un solo inicio sirve para todas.

Funciona en segundo plano desde que inicias sesión en tu dispositivo. Te avisa cuando el bucle se activa y cada vez que empieza una ventana nueva, y cada dispositivo tiene una app de ajustes.

## Windows

1. Descarga [UsageLimitResetter-Windows.zip](https://github.com/Lieztz3r/UsageLimitResetter/releases/latest/download/UsageLimitResetter-Windows.zip), descomprímelo y haz doble clic en **Install-Windows.cmd**.
   O pega esto en PowerShell: `irm https://github.com/Lieztz3r/UsageLimitResetter/releases/latest/download/install.ps1 | iex`
2. Abre **UsageLimitResetter** desde el menú Inicio o el ícono de la bandeja para ver el estado y cambiar los ajustes.

## macOS y Linux

1. En una terminal, ejecuta: `curl -fsSL https://github.com/Lieztz3r/UsageLimitResetter/releases/latest/download/install.sh | sh`
   O descarga [UsageLimitResetter-macOS-Linux.tar.gz](https://github.com/Lieztz3r/UsageLimitResetter/releases/latest/download/UsageLimitResetter-macOS-Linux.tar.gz), descomprímelo y ejecuta `sh install.sh`.
2. Abre **UsageLimitResetter** desde Aplicaciones (macOS) o el menú de apps (Linux), o ejecuta `ulr gui`.

La versión de escritorio necesita [Claude Code](https://claude.com/claude-code) con sesión iniciada en una cuenta Pro o Max, y Node.js 18 o posterior. El instalador ofrece instalar ambos.

## Android

1. En tu teléfono, descarga [UsageLimitResetter.apk](https://github.com/Lieztz3r/UsageLimitResetter/releases/latest/download/UsageLimitResetter.apk) y ábrelo. Si Android lo pide, permite que tu navegador instale apps.
2. En la app, elige **Automático** o **Avisar** e inicia sesión en claude.ai una vez. Usa **Continuar con correo**, porque el inicio con Google no funciona dentro de apps.
3. Para que las ventanas empiecen a tiempo, permite las **alarmas exactas** y desactiva la **optimización de batería** cuando la app lo pida.

Requiere Android 8.0 (Android 26) o posterior.

## Extensión de navegador (opcional)

- **Chrome, Edge, Brave:** descarga [UsageLimitResetter-Chromium-Extension.zip](https://github.com/Lieztz3r/UsageLimitResetter/releases/latest/download/UsageLimitResetter-Chromium-Extension.zip) y descomprímelo. Abre `chrome://extensions`, activa el **Modo de desarrollador**, pulsa **Cargar descomprimida** y elige la carpeta.
- **Firefox:** descarga [UsageLimitResetter-Firefox-Extension.zip](https://github.com/Lieztz3r/UsageLimitResetter/releases/latest/download/UsageLimitResetter-Firefox-Extension.zip). Abre `about:debugging`, elige **Este Firefox**, pulsa **Cargar complemento temporal** y selecciona el zip.

## Cómo inicia una ventana

- **Windows, macOS y Linux:** lee la hora exacta del reinicio desde la API de uso de Anthropic, con tu propia sesión de Claude Code. 45 segundos después del reinicio envía `.` con el modo sin interfaz oficial de Claude Code (`claude -p`, con Haiku: unos 600 tokens de entrada y 3 de salida).
- **Android y el modo Automático de la extensión:** envían `.` desde claude.ai en un chat incógnito oculto. Los términos de consumo de Anthropic restringen el acceso automatizado a claude.ai, así que usa el modo Automático bajo tu criterio. El modo **Avisar** nunca envía nada por sí solo.
- **Modos:** en todas las apps puedes elegir **Automático**, **Avisar** o **En pausa**, definir el mensaje, la espera tras el reinicio y un horario activo opcional, y elegir qué notificaciones recibes.

## Verifica tu descarga

`latest.json` y `SHA256SUMS.txt` de cada versión incluyen el SHA-256 de cada archivo.

El APK está firmado con la clave del proyecto. El SHA-256 de su certificado es `717acd12b5b329256dd858374767416e21b7841c213ad416e57c1fda527b80a2`.

**Usa únicamente archivos adjuntos a las versiones de este repositorio.**

## Privacidad

No hay cuentas, analítica, rastreo ni servidores de terceros. La app de escritorio solo se comunica con Anthropic, usando tu propia sesión de Claude Code. Su ventana de ajustes es una página local en `127.0.0.1`, protegida con una clave aleatoria. La app de Android y la extensión solo se comunican con claude.ai. Consulta la [política de privacidad completa](PRIVACY.md).

Este repositorio contiene esta página y la política de privacidad. Las versiones incluyen las apps listas para instalar. La app de escritorio y la extensión vienen como JavaScript legible, bajo licencia MIT.

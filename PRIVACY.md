# Privacy policy — UsageLimitResetter

*Effective November 28, 2026.*

UsageLimitResetter starts your Claude 5-hour usage window when it resets. It has no accounts, no ads, no analytics, no crash reporting and no servers of its own. This policy explains what data it uses and where that data goes.

## Data that stays on your device

- **Settings and status:** your settings, the last known reset time, the last result and a short log.
  - On desktop, these files are in `%LOCALAPPDATA%\UsageLimitResetter` (Windows) or `~/.usage-limit-resetter` (macOS, Linux).
  - On Android, they are in the app's private storage and are excluded from Android cloud backups.
- **Your Claude sign-in:**
  - The desktop app reads the sign-in token that Claude Code already stores on your computer. It keeps the token in memory only for each request and never writes it to its own files or logs.
  - The Android app keeps the claude.ai sign-in you make inside it in its private WebView storage. **Sign out** or uninstalling the app removes it.
- **Settings window (desktop):** a local page on `127.0.0.1`, reachable only from your own device and protected by a random key.

## Where data goes

| Service | When | What it receives |
|---|---|---|
| Anthropic usage API (`api.anthropic.com/api/oauth/usage`) | Desktop app: about every 30 minutes, and around each reset | Your own Claude Code sign-in token, used only to read your usage |
| Claude Code (`claude -p`) | Desktop app: once per 5-hour window in Auto mode | The message you chose (`.` by default), sent to Anthropic by Claude Code. Claude Code's own telemetry and error reporting are turned off for these runs |
| claude.ai | Android app and browser extension: around each reset, and when you open the app | Requests made with your own claude.ai session to read your usage. In Auto mode, also the message you chose, sent in an incognito chat |
| GitHub | Only when you download a release or run the one-line installer | Standard download requests ([GitHub privacy statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement)) |
| Node.js and Claude Code installers | Only if you agree during installation | Your package manager (winget, Homebrew, apt and others) and Anthropic's official Claude Code installer |

Anthropic handles the requests above under its own privacy policy. The developer of UsageLimitResetter never receives any of your data.

## Permissions (Android)

- **Internet:** to reach claude.ai.
- **Notifications:** to tell you when the loop is activated, when a window starts, and when something needs your attention.
- **Exact alarms and run at startup:** to check right when your window resets, and to resume after a restart.
- **Battery optimization exemption (optional):** so Android does not delay the check.

## Deleting your data

- **Desktop:** run `Uninstall-Windows.cmd`, `sh install/uninstall.sh` or `ulr uninstall --purge`.
- **Android:** uninstall the app.
- **Extension:** remove it from your browser.

The developer stores nothing about you, so there is nothing else to delete.

## Contact and changes

For questions, open an issue at <https://github.com/Lieztz3r/UsageLimitResetter/issues>. If this policy changes, the new version will be published here with a new date.

---

# Política de privacidad — UsageLimitResetter

*Vigente desde el 28 de noviembre de 2026.*

UsageLimitResetter inicia tu ventana de uso de 5 horas de Claude cuando se reinicia. No tiene cuentas, anuncios, analítica, reportes de fallos ni servidores propios. Esta política explica qué datos usa y adónde van.

## Datos que se quedan en tu dispositivo

- **Ajustes y estado:** tus ajustes, la última hora de reinicio conocida, el último resultado y un registro breve.
  - En escritorio, estos archivos están en `%LOCALAPPDATA%\UsageLimitResetter` (Windows) o `~/.usage-limit-resetter` (macOS, Linux).
  - En Android, están en el almacenamiento privado de la app y no se incluyen en los respaldos en la nube de Android.
- **Tu sesión de Claude:**
  - La app de escritorio lee el token de sesión que Claude Code ya guarda en tu computador. Lo mantiene en memoria solo durante cada solicitud y nunca lo escribe en sus archivos ni registros.
  - La app de Android guarda la sesión de claude.ai que inicias dentro de ella en su almacenamiento privado de WebView. **Cerrar sesión** o desinstalar la app la elimina.
- **Ventana de ajustes (escritorio):** una página local en `127.0.0.1`, accesible solo desde tu propio dispositivo y protegida con una clave aleatoria.

## Adónde van los datos

| Servicio | Cuándo | Qué recibe |
|---|---|---|
| API de uso de Anthropic (`api.anthropic.com/api/oauth/usage`) | App de escritorio: cada unos 30 minutos y en torno a cada reinicio | Tu propio token de sesión de Claude Code, usado solo para leer tu uso |
| Claude Code (`claude -p`) | App de escritorio: una vez por ventana de 5 horas, en modo Automático | El mensaje que elegiste (`.` por defecto), enviado a Anthropic por Claude Code. La telemetría y los reportes de errores de Claude Code se desactivan en estas ejecuciones |
| claude.ai | App de Android y extensión: en torno a cada reinicio y al abrir la app | Solicitudes hechas con tu propia sesión de claude.ai para leer tu uso. En modo Automático, también el mensaje que elegiste, enviado en un chat incógnito |
| GitHub | Solo al descargar una versión o usar el instalador de una línea | Solicitudes normales de descarga ([declaración de privacidad de GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement)) |
| Instaladores de Node.js y Claude Code | Solo si aceptas durante la instalación | Tu gestor de paquetes (winget, Homebrew, apt y otros) y el instalador oficial de Claude Code de Anthropic |

Anthropic trata las solicitudes anteriores según su propia política de privacidad. El desarrollador de UsageLimitResetter nunca recibe tus datos.

## Permisos (Android)

- **Internet:** para comunicarse con claude.ai.
- **Notificaciones:** para avisarte cuando se activa el bucle, cuando empieza una ventana y cuando algo requiere tu atención.
- **Alarmas exactas e inicio al encender:** para revisar justo cuando tu ventana se reinicia y para reanudar tras un reinicio.
- **Exención de optimización de batería (opcional):** para que Android no retrase la revisión.

## Borrar tus datos

- **Escritorio:** ejecuta `Uninstall-Windows.cmd`, `sh install/uninstall.sh` o `ulr uninstall --purge`.
- **Android:** desinstala la app.
- **Extensión:** quítala de tu navegador.

El desarrollador no guarda nada sobre ti, así que no hay nada más que borrar.

## Contacto y cambios

Para preguntas, abre un issue en <https://github.com/Lieztz3r/UsageLimitResetter/issues>. Si esta política cambia, la nueva versión se publicará aquí con una fecha nueva.

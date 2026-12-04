<div align="center">

# KAPTURA

**Descarga videos de YouTube, TikTok, Instagram y muchas páginas más. Pega el link y listo.**

Creado por **ImZGhosty**

</div>

---

## Cómo instalar

1. Entra a [Releases](https://github.com/Im-ZGhosty/kaptura/releases).
2. Descarga **Kaptura-Setup-2.0.0.dev1.exe** (o el instalador más nuevo).
3. Ábrelo y sigue los pasos. No necesitas permisos de administrador.

Después Kaptura se actualiza sola.

## ¿Qué es Kaptura?

Kaptura es un programa para Windows que guarda en tu PC los videos que ves en internet. Lo pensamos para que sea **rápido, ligero y muy fácil de usar**, sin pantallas llenas de opciones raras. Pegas un link, eliges si lo quieres como video, solo audio o listo para WhatsApp, y Kaptura hace el resto mientras tú sigues con lo tuyo.

> Kaptura está en desarrollo. Hoy existe una **versión de consola** que ya funciona y se está construyendo la **app de escritorio**, con ventanas, animaciones y su propio instalador.

## Lo que puedes hacer

- **Descargar de muchas páginas:** YouTube, TikTok, Instagram, X, Twitch, Reddit, Vimeo y muchas más.
- **Varios links a la vez:** pega una lista y se descargan juntos, cada uno con su barra de progreso.
- **Solo el audio:** guarda la música o el audio en MP3.
- **Listo para WhatsApp:** si un video no se puede mandar por WhatsApp, Kaptura crea una copia que sí, sin tocar el original.
- **Modo escucha:** copias un link mientras navegas y Kaptura te pregunta si lo descarga.
- **Videos que piden iniciar sesión:** usa la sesión de tu navegador. Tus datos nunca salen de tu PC.
- **Arrastrar y soltar:** suelta un `.txt` con links para descargarlos, o un video para convertirlo para WhatsApp.
- **Control de velocidad:** pon un límite y decide cómo se reparte entre varias descargas, en orden, por igual o por prioridad.
- **Portadas e información:** cada descarga muestra su portada, el canal, el formato y el tiempo que falta.

## Cómo se usa

1. Copia el link del video que quieres.
2. Pégalo en Kaptura.
3. Elige **Video**, **Solo audio** o **WhatsApp**.
4. Pulsa **Descargar**. Los archivos se guardan en tu carpeta **Descargas › Kaptura**.

## Objetivos

- **Ligera:** abre rápido y no gasta recursos de más.
- **Fácil:** que cualquiera la pueda usar sin explicaciones.
- **Fluida:** cada movimiento con su animación, hasta los números.
- **Siempre al día:** que se actualice sola para seguir funcionando cuando las páginas cambian.

## Hoja de ruta

### Versión 2.0, la app de escritorio

- [x] Prototipo de la app con el estilo "Carrete"
- [x] Núcleo de descargas con ajustes, historial, WhatsApp y cookies del navegador
- [x] Pantalla de descargas con portadas, dos vistas, cancelar, reintentar y arrastrar archivos
- [x] Límite de velocidad y prioridades por descarga
- [x] Historial con buscador
- [x] Ajustes, incluido el formato del archivo al descargar (MP4, MKV, AVI, WebM, MOV y MP3, M4A, OPUS, FLAC, WAV)
- [x] Modo escucha y modo Fantasma, escondida junto al reloj
- [x] Abrir con Windows y abrir minimizada
- [x] Instalador y desinstalador propios, con el estilo de la app
- [ ] Firma digital del instalador
- [x] Actualizaciones automáticas desde GitHub, también para el programa que descarga los videos
- [ ] Página de descarga
- [ ] Pruebas en Windows 10 y 11 y versión 2.0.0

### Después

- [ ] Menú del clic derecho de Windows y «Enviar a»: convertir para WhatsApp o extraer el audio sin abrir la app
- [ ] Burbuja del fantasma: suelta archivos sobre ella para procesarlos al momento
- [ ] App para Android
- [ ] Sección para convertir videos y audios que ya tienes a otros formatos, también desde el clic derecho

## Requisitos

- **Windows 10 u 11.**
- Para usarla no necesitas instalar nada más. El instalador trae todo lo necesario y no pide permisos de administrador.

## De qué está hecha

| Parte | Tecnología |
|---|---|
| Lógica del programa | Python 3.13 |
| Descargas | yt-dlp |
| Video y audio | FFmpeg |
| Ayudante para YouTube | QuickJS |
| Ventana | pywebview con el motor de Microsoft Edge (WebView2) |
| Instalador | Propio, con la misma tecnología que la app, empaquetado con PyInstaller |
| Interfaz | HTML, CSS y JavaScript, sin librerías pesadas |
| Iconos | Font Awesome Free |
| Tipografía | JetBrains Mono |

## Créditos

Kaptura existe gracias a estos proyectos. ¡Gracias a todas las personas que los hacen posibles!

- **[Font Awesome Free](https://fontawesome.com)**: los iconos de la interfaz son de Fonticons, Inc. y tienen licencia [CC BY 4.0](https://fontawesome.com/license/free).
- **[JetBrains Mono](https://www.jetbrains.com/lp/mono/)**: la tipografía de la marca y los números, con licencia SIL OFL 1.1.
- **[yt-dlp](https://github.com/yt-dlp/yt-dlp)**: el que de verdad descarga los videos, con licencia Unlicense.
- **[pywebview](https://pywebview.flowrl.com)**: la ventana de la app, con licencia BSD-3-Clause.
- **[FFmpeg](https://ffmpeg.org)**: convierte el audio y el video. Kaptura incluye la compilación de [gyan.dev](https://www.gyan.dev/ffmpeg/builds/), con licencia GPL v3, y la usa como un programa aparte. Su código fuente está en ffmpeg.org.
- **[QuickJS-ng](https://github.com/quickjs-ng/quickjs)**: el pequeño motor de JavaScript que necesita yt-dlp para YouTube, con licencia MIT.

## Uso responsable

Kaptura es para uso personal. Respeta los derechos de autor del contenido que descargues: no lo vuelvas a subir ni lo vendas.

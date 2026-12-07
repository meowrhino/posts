# posts · meowrhino

Herramienta en un solo `index.html` (vanilla HTML/CSS/JS, sin build ni dependencias) para montar posts de Instagram:
grabación de pantalla (o captura) dentro de una ventana con sombra de macOS, sobre un fondo ampliado del mismo contenido,
con baja opacidad y grano. Exporta MP4 (MediaRecorder sobre el canvas) o PNG.

Se publica en https://posts.meowrhino.studio (GitHub Pages, archivo `CNAME`).

## Medidas de referencia (sacadas de los posts de Figma)

Marco del post en Figma: **1280 × 1600**.

Captura de ventana de macOS con sombra (PNG 2784 × 1824, retina 2×):
- ventana opaca: **2560 × 1600 px**, en x 112–2671, y 76–1675 del PNG
- en Figma la captura (con su sombra) se coloca a escala 0,40 → **1114 × 729,86**, centrada en el marco
- por tanto la ventana mide **1024 × 640** en el marco (= **80 % del ancho**), con su borde superior en y ≈ 465,5
  → centro de la ventana a **49,1–49,25 % de la altura** (la sombra cae más por abajo, por eso no está al 50 %)
- radio de esquina ≈ 40 px en la captura → **1,56 % del ancho de la ventana** (16 px a 1280)
- sombra (ajuste a la curva de alfa medida): negro al **72–74 %**, sigma **40,6 px** (= 1,59 % del ancho de ventana),
  desplazada **35 px hacia abajo** (= 1,37 %). En canvas: `shadowBlur = 2 × sigma`.
- contorno fino oscuro alrededor de la ventana (el borde de 1 px de macOS)

Comparando el render de la herramienta con la captura real colocada como en Figma, la diferencia media es < 2 niveles de gris sobre 255.

Fondo: dos preajustes vistos en los posts
- **Claro** (bárbara, paula): base `#c4c4c2`, fondo al ~42 %, grano 16 %
- **Oscuro** (la diega): base casi negra, fondo al ~66 %, grano 18 %

## Modos de fondo
- **Quieto**: un fotograma elegido (control «Momento» o «Fondo = fotograma actual»); solo se mueve la ventana.
- **En movimiento**: el fondo sigue a la grabación.
- **Fondo aparte**: cualquier imagen o vídeo como fondo.

## Notas
- El vídeo se exporta en tiempo real: hay que dejar la pestaña visible.
- Brave/Chrome sacan MP4 (H.264). Si algún navegador da WebM, convertir antes de subir a Instagram.
- Grabaciones `.mov` HDR pueden no abrir: grabar en SDR (Más compatible) desde ⇧⌘5 → Opciones.
- «Recorte automático» quita la transparencia de un PNG con sombra o el borde negro de «Grabar ventana» de macOS Tahoe.
  Al cargar solo se aplica si lo detectado llena el contorno de su caja (una ventana): una web negra grabada con
  «Grabar parte seleccionada» se deja entera. El botón lo aplica siempre; «Quitar recorte» lo deshace.
- Los ajustes se guardan en `localStorage` del navegador.

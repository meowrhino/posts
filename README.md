# posts · meowrhino

Herramienta en un solo `index.html` (vanilla HTML/CSS/JS, sin build ni dependencias) para montar posts de Instagram:
grabación de pantalla (o captura) dentro de una ventana con sombra de macOS, sobre un fondo ampliado del mismo contenido,
con baja opacidad y grano. Exporta MP4 (WebCodecs, con los mismos fotogramas que la grabación; MediaRecorder donde no lo hay) o PNG.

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
- Brave/Chrome exportan con WebCodecs (H.264, 30 Mbps): el vídeo se reproduce a media velocidad y se codifica cada
  fotograma que presenta, con su tiempo original. El MP4 sale con los mismos fotogramas que la grabación (60 fps si
  es de ⇧⌘5) y tarda el doble de lo que dura el tramo. Hay que dejar la pestaña visible; si se pierde algún
  fotograma, lo dice al acabar.
  (Ir fotograma a fotograma con seeks también es exacto, pero una grabación retina con pocos fotogramas clave
  tardaba 15 s por segundo de vídeo. Y si se hace, hay que ir al centro del fotograma: en el borde, el redondeo
  repite unos y se salta otros.)
- En navegadores sin WebCodecs se graba en tiempo real con MediaRecorder: hay que dejar la pestaña visible, y si
  sale WebM, convertir antes de subir a Instagram.
- «Entrada animada»: la ventana aparece y sube durante 0,7 s desde la entrada del tramo. Apagada por defecto.
- «Preajustes»: se guardan con nombre en `localStorage` (medidas, fondo, texto y formato).
- Grabaciones `.mov` HDR pueden no abrir: grabar en SDR (Más compatible) desde ⇧⌘5 → Opciones.
- «Recorte automático» quita la transparencia de un PNG con sombra o el borde negro de «Grabar ventana» de macOS Tahoe.
  Al cargar solo se aplica si lo detectado llena el contorno de su caja (una ventana): una web negra grabada con
  «Grabar parte seleccionada» se deja entera. El botón lo aplica siempre; «Quitar recorte» lo deshace.
- Los ajustes se guardan en `localStorage` del navegador.
- El texto del post usa Geist, alojada en `fonts/` (licencia OFL). Sin Google Fonts.

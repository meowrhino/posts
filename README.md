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
- por tanto la ventana mide **1024 × 640** en el marco (= **80 % del ancho**). En «oriol 1» la captura está en x 83, y 435
  (leído del archivo de Figma), así que el borde superior de la ventana cae en **465,4**
  → centro de la ventana a **49,09 % de la altura** (la sombra cae más por abajo, por eso no está al 50 %).
  Antes estaba a 49,25 % y la ventana quedaba 2,6 px más baja que en Figma (medido el 14-12).
- radio de esquina ≈ 40 px en la captura → **1,56 % del ancho de la ventana** (16 px a 1280)
- sombra (ajuste a la curva de alfa medida): negro al **72–74 %**, sigma **40,6 px** (= 1,59 % del ancho de ventana),
  desplazada **35 px hacia abajo** (= 1,37 %). En canvas: `shadowBlur = 2 × sigma`.
- contorno fino oscuro alrededor de la ventana (el borde de 1 px de macOS)

Comparando el render de la herramienta con la captura real colocada como en Figma, la diferencia media es < 2 niveles de gris sobre 255.

Fondo (marco «fondo» de Figma): relleno **blanco**, la imagen ampliada al **100 %** y dos efectos **Noise** encima:
- capa 1: **Mono**, negro 25 %, tamaño 0,5, densidad 100 %
- capa 2: **Duo**, negro 25 % + blanco 25 %, tamaño 0,5, densidad 100 %

El gris que se ve (~199 de 255 donde la web es blanca) sale del ruido. Cómo es el Noise de Figma, medido el 14-12
exportando muestras desde el propio Figma:
- un grano mide **«tamaño» / 2 px** del marco: 0,5 → ¼ de px a 1×, ½ px a 2×. Cada píxel es la media de sus granos.
- las **dos capas usan el mismo patrón**: donde la Mono pone negro, la Duo pone blanco (su color 2), y donde la Mono no
  pone nada, la Duo pone negro. Así solo salen dos grises, 191 y 207, y el fondo queda **casi liso: 199 ± 2 a 1×,
  ± 4 a 2×**. (Con capas independientes, como lo teníamos, salía ± 20 y el grano se veía mucho.)
- Figma guarda la captura retina a la **mitad** (1392 × 912: la ventana, a 1280 px) y al ampliarla **no la suaviza**:
  el fondo sale en bloques (3,7 px a 1× con el zoom de «oriol 1»). La herramienta lleva siempre la ventana a 1280 px
  y la amplía sin suavizar, venga la grabación a 1× o retina (primero la partía por la mitad, y con una grabación
  a 1× los bloques salían el doble y el texto no se leía). Un «fondo aparte» se dibuja tal cual.
La herramienta calcula el ruido una vez (≈ 0,5 s al cambiar un ajuste del ruido) y lo reutiliza en cada fotograma.

Encuadre del fondo por defecto, el de «oriol 1» (leído del recorte de la imagen en Figma): **zoom 1,83×**, centrado en
horizontal y con el centro al **42 %** del alto de la ventana. Antes era 2,6× y 40 %.

Preajustes de fondo: **Claro** (blanco, imagen al 100 %) y **Oscuro** (casi negro, imagen al 66 %).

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
- «Ajustes guardados»: preajustes con nombre en `localStorage` (medidas, fondo, ruido, texto y formato), y «Descargar .json»
  / «Cargar .json» con los ajustes de ahora y todos los preajustes, para recuperarlos en otro navegador.
- Panel: «abrir» arriba, pestañas (fondo · ruido · ventana · texto · guardado; se recuerda la última), y formato y
  exportar fijos abajo. Reproducir, tramo («[ entrada», «salida ]»), «momento» y «exportar vídeo» solo salen con un
  vídeo cargado, y van bajo el post. Doble clic en el nombre de un deslizador lo devuelve a su valor por defecto.
- Grabaciones `.mov` HDR pueden no abrir: grabar en SDR (Más compatible) desde ⇧⌘5 → Opciones.
- «Recorte automático» quita la transparencia de un PNG con sombra o el borde negro de «Grabar ventana» de macOS Tahoe.
  Al cargar solo se aplica si lo detectado llena el contorno de su caja (una ventana): una web negra grabada con
  «Grabar parte seleccionada» se deja entera. El botón lo aplica siempre; «Quitar recorte» lo deshace.
- Los ajustes se guardan en `localStorage` del navegador.
- El texto del post usa por defecto **Inknut Antiqua**, la letra de meowrhino.studio (copiada de `becasDigMeow/fonts`);
  también se puede poner Geist. Las dos, alojadas en `fonts/`, sin Google Fonts. La interfaz va con la letra del sistema.

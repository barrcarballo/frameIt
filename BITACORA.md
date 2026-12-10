# Bitácora de desarrollo — FrameIt

UI táctil de la cabina de fotos FrameIt (Raspberry Pi 3 + iPad Air vía noVNC,
Chromium en modo kiosco, 1024×768 horizontal). Vanilla HTML/CSS/JS, sin
frameworks. Construida a partir del archivo de Figma `frameIt_UI`
(`ilIGLfdxQmZx48uP4MAs38`), pantalla por pantalla.

---

## Sesión 1 — 04/09

### Objetivo
Arrancar la UI: conectar el MCP de Figma, extraer las pantallas del diseño y
construir las primeras en código.

### Setup
- Se autorizó el MCP de Figma (claude.ai/connectors) para poder leer el archivo de diseño.
- Se relevaron las 7 pantallas que existen en el archivo de Figma:
  1. `01.unboarding` → Bienvenida
  2. `02.mode` → Selección de modo
  3. `03.selection` → Selección de marco
  4. `04.capturing` → Captura
  5. `05.preview` → Preview
  6. `06.background` → Selección de fondo
  7. `07.export` → Entrega
  - **Falta diseñar en Figma la 8va pantalla del brief (Agradecimiento).**
- Estructura de proyecto creada:
  - `index.html` — single-page app, todas las pantallas como `<section data-screen="...">` dentro de `#app` (stage fijo 1024×768), solo una visible a la vez.
  - `css/styles.css` — design tokens en `:root` + una sección por pantalla.
  - `js/app.js` — screen manager (`showScreen`, `session` state, idle timeout 60s en pantallas intermedias / 2min en entrega).
  - `assets/` — `logo/`, `img/`, `frames/`, `fonts/`.

### Decisiones tomadas
- **Isologo (Momo Trust Display):** no se usa como fuente web (el usuario no tiene el archivo de esa tipografía) — se exporta como SVG estático desde Figma y se usa como imagen (`assets/logo/isologo.svg`).
- **Alumni Sans Pinstripe:** se verificó que sí es una Google Font real, pero **solo existe el weight 400 (Regular)** — el brief menciona Semibold/Bold pero no existen en la fuente real. Se decidió auto-hostear el `.ttf` localmente en `assets/fonts/` (no vía CDN de Google), pensando en que la Raspberry Pi puede no tener internet estable durante un evento.
- **Colores reales del archivo de Figma difieren del brief** (`frameit-brief-desarrollo.md`):
  | Uso | Brief | Figma real (usado en código) |
  |---|---|---|
  | Vinotinto | `#3D0A05` | `#3D0303` |
  | Rojo FrameIt | `#A30F0A` | `#950606` |
  | Rosa institucional | `#F5DCDC` | `#FFDEDE` |
  - *Pendiente: actualizar el brandbook si corresponde.*
- **Corner-bracket motif:** se estandarizó como elemento reutilizable (`assets/logo/corner-bracket.svg`) con margen de **42px horizontal / 112px vertical** desde cada borde de la pantalla (calcado del archivo de Figma). Regla de layout acordada: los brackets delimitan el "área segura" — el contenido interactivo se ajusta para entrar (o quedar deliberadamente afuera) de ese rectángulo, nunca al revés.
- **Cámara (MVP de escritorio):** para poder probar en la compu antes de tener la Pi con la webcam USB, se usa `getUserMedia` del navegador con fallback a una foto estática si falla el permiso o no hay cámara. Queda marcado con un comentario `TODO` en el HTML el punto exacto donde se reemplaza por el feed real (OpenCV/v4l2) en producción.
- **Estilo de tipografía:** por pedido puntual del usuario, `body` lleva `-webkit-text-stroke: 1px currentColor` (refuerza el trazo fino de Alumni Sans Pinstripe). No estaba en el brief original, es una decisión de esta sesión.

### Pantallas construidas
- ✅ **01 — Bienvenida:** fondo con foto institucional + tint rosa, isologo centrado, "Toca para comenzar".
- ✅ **02 — Selección de modo:** dos tarjetas clickeables (Foto tira / Foto individual), cada una con un stack de polaroids superpuestos y rotados (fan), corner-brackets en las 4 esquinas. Al tocar una, guarda `session.mode` y navega a la pantalla 3.
- ✅ **03 — Selección de marco:** preview de cámara en vivo (con fallback), overlay del marco generativo seleccionado, 6 miniaturas de marcos para elegir, botón de captura que navega a la pantalla 4.

### Bugs encontrados y resueltos
1. **SVG del logo con fondo indebido:** al exportar el nodo del isologo desde Figma, el export arrastró elementos de fondo de la pantalla ancestro (rects sin `fill` → negro por defecto, más un `mask group` completo de la pantalla de bienvenida). Se limpió el SVG a mano dejando solo los grupos reales del logo.
2. **Stroke de la tipografía "sin efecto":** en realidad sí se aplicaba, pero el navegador estaba sirviendo CSS cacheado — se resolvió con hard refresh.
3. **Label "Foto tira" tapado:** el contenedor del stack de polaroids (`.photo-stack--strip`) tenía altura fija insuficiente para la tarjeta rotada más alta (la rotación agranda el bounding box: `|w·cos(a)|+|h·sin(a)|` de ancho, `|w·sin(a)|+|h·cos(a)|` de alto) — se agrandó el contenedor.
4. **Watermark superpuesto a la última foto en "Foto tira":** cálculo de alto de contenido con `box-sizing:border-box` que olvidó restar el `border` (no solo el padding) — 2px de diferencia causaban la superposición. Se corrigió sumando margen extra.
5. **Cámara mostraba siempre la foto estática pese a tener permiso concedido:** bug real de CSS — `.camera-photo { display:block }` (regla de autor) tiene la misma especificidad que `[hidden] { display:none }` (regla del user-agent), y al venir después en la cascada le ganaba, anulando el atributo `hidden` del fallback. Se agregó `.camera-photo[hidden] { display:none }` para desempatar a favor del estado oculto.
6. **`getUserMedia` no funciona sobre `file://`:** requiere contexto seguro (HTTPS o localhost). Se levantó un servidor local (`python3 -m http.server 8080`) para poder probar la cámara real.
7. **Marco de cámara pisaba las miniaturas:** el alto original (622px, calcado de una lectura de metadata que no coincidía con el `get_design_context` real) hacía que la foto terminara en y=702, invadiendo el inicio de las miniaturas (y=656). Se resolvió recalculando todo el layout vertical para que la cámara ocupe el área delimitada por los corner-brackets (112px a 656px) y las miniaturas queden afuera, en el margen inferior.

### Pendientes para la próxima sesión (cerrados en Sesión 2, ver abajo)
- ~~Construir pantallas 04 a 07~~ → hecho.
- Definir contenido de la pantalla **08 — Agradecimiento** (no existe todavía en el archivo de Figma).
- Reemplazar `getUserMedia` por el feed real de la webcam USB vía OpenCV/v4l2 cuando se pruebe en la Raspberry Pi.

---

## Sesión 2 — 10/09

### Objetivo
Terminar las pantallas que faltaban del flujo (04 a 07) y dejar la entrega
(QR + descarga de la foto) funcionando de verdad, no solo de mockup.

### Pantallas construidas
- ✅ **04 — Captura:** cuenta regresiva real (3→2→1), overlay de "spotlight" de recorte (`box-shadow: 0 0 0 9999px` para oscurecer todo lo que queda afuera del recuadro), contador "Foto X de 3" en modo tira. Al llegar a cero, compone el frame elegido sobre la foto y guarda el resultado.
- ✅ **05 — Preview:** arma la tira de impresión (1 o 3 celdas según el modo) con las fotos reales ya capturadas; mat bordó con el logo claro al pie, fiel al diseño de Figma. "Volver a intentarlo" repite toda la secuencia de tomas; "Sí, me gustó" avanza a fondo.
- ✅ **06 — Selección de fondo:** 3 fondos seleccionables, cada uno con el efecto de abanico de 2 tiras rotadas y oscurecidas/con sombra (igual que Figma), mat claro tipo polaroid real, un solo logo fijo abajo (no rota con las tiras).
- ✅ **07 — Entrega:** composición final (fondo elegido + tira), countdown real de 2 minutos sincronizado con el idle timer, y QR **funcional** que sirve para descargar la foto (ver Decisiones).

### Decisiones tomadas
- **Ratio de recorte de cámara confirmado: ~106:97** (casi cuadrado), consistente con las celdas de foto que ya usaban las otras pantallas del mockup — no un portrait alargado. La "verticalidad" del brief viene de apilar varias fotos + el pie de marca, no de que cada foto individual sea portrait.
- **Modo "tira" saca 3 fotos reales**, una por una con su propia cuenta regresiva (no la misma foto repetida 3 veces). El reintento desde Preview repite las 3 tomas.
- **El marco generativo elegido SÍ queda grabado en la foto capturada** (antes solo se veía como overlay visual en pantalla, pero `capturePhoto()` no lo dibujaba en el canvas). *Ojo:* los PNG de marco son anchos (1024×572, ~1.79) pensados para el preview panorámico completo; al recortarlos al ratio casi cuadrado del capture, parte de la decoración (que suele estar cerca de los bordes) puede quedar afuera. Aceptado como límite del MVP — la solución real es reexportar los marcos ya pensados para ese ratio.
- **QR real y funcional, con mini servidor local (`server.py`):** el QR ya no es una imagen decorativa — usa la librería `qrcodejs` (MIT, vendorizada en `js/vendor/`, sin depender de internet) para generar un código que apunta a la foto recién subida. `server.py` es un server de Python (solo stdlib, sin Flask) que sirve el sitio estático y expone `POST /api/upload-photo`, que guarda la imagen en `uploads/latest.png`.
- **La foto que se descarga por QR incluye el fondo elegido**, no son solo las fotos crudas: se compone en un canvas (fondo recortado a pantalla completa + mat blanco con la tira + logo claro al pie), simplificando el efecto de abanico rotado de la pantalla 6 (más directo de dibujar en canvas y mejor como recuerdo descargable).
- **Gotcha real de red para probar el QR:** si el kiosco se abre como `http://localhost:8080`, el QR queda con `localhost` codificado — inútil para otro celular, porque en ESE celular "localhost" es él mismo. Para probar de verdad hay que abrir el server por la IP de LAN de la compu (ej. `http://192.168.1.61:8080`).
- **Gotcha real de cámara vs. QR en desarrollo:** `getUserMedia` exige contexto seguro (HTTPS o `localhost`/`127.0.0.1`); una IP de LAN por HTTP plano no cuenta como seguro, así que ahí la cámara cae al fallback estático. Para probar cámara y QR juntos en una sola sesión de test hace falta el flag de Chrome `--unsafely-treat-insecure-origin-as-secure=http://<IP>:PUERTO` (solo para desarrollo local; en producción, en la Pi, el video no va a venir de `getUserMedia` sino del backend OpenCV/v4l2, así que este problema no existe en producción).

### Bugs encontrados y resueltos
1. **Accidente: sobreescribí `index.html` con contenido literal.** Intenté usar `$(bat --plain archivo)` como *contenido* de un `Write` en vez de leerlo primero — el placeholder quedó escrito tal cual y se perdió todo el archivo. Se reconstruyó completo a mano a partir del historial de la sesión (CSS y JS no se vieron afectados). Lección: nunca usar sustitución de comandos como contenido de una escritura — siempre `Read` primero.
2. **Idas y vueltas con el color del mat de la tira de impresión:** el pedido de "marco claro, logo abajo" era solo para las tarjetas de fondo (pantalla 6), no para Preview (pantalla 5) — ahí el diseño real de Figma es mat bordó con el logo claro adentro. Quedó así: bordó+logo-adentro en Preview, claro+logo-afuera-único en Selección de fondo.
3. **Simplifiqué de más el "efecto abanico" de Selección de fondo** en el primer intento (una sola tira derecha, sin rotación); el diseño real tiene 2 tiras superpuestas y rotadas (13.49° y -16.71°, una atrás oscurecida sin sombra, otra adelante a color con sombra). Se rehizo fiel al diseño.
4. **Logo duplicado en las tarjetas de fondo:** al principio cada una de las 2 tiras rotadas tenía su propio logo (2 por tarjeta). Se movió a un único logo fijo por tarjeta, que no rota con las tiras.

### Pendientes para la próxima sesión
- Definir contenido de la pantalla **08 — Agradecimiento** (sigue sin existir en el archivo de Figma).
- Reemplazar `getUserMedia` por el feed real de la webcam USB vía OpenCV/v4l2 en la Raspberry Pi — cuando eso pase, el problema de cámara-vs-QR en local deja de existir.
- Pensar la galería web pública real (hoy el QR apunta a un archivo servido por `server.py` en la red local, sirve para probar pero no es la galería con analytics que describe el brief para el tier Corporate).
- Evaluar comprimir `assets/img/bg-*.png` (pesan bastante para un Pi 3) y los marcos generativos, pensando en performance real en el hardware final.
- Correr `python3 server.py` (no `python3 -m http.server`) al retomar — reemplaza al server viejo y agrega el endpoint de subida de fotos.

---

## Sesión 3 — 29/10

### Objetivo
Pushear el proyecto a GitHub para deploy en Vercel, y arrancar dos features nuevas: compartir la foto a Instagram desde el QR, y generación de marcos por IA.

### Hecho
- **Repo en GitHub:** `git init`, `.gitignore` (excluye `.atl/`, `uploads/*`, cruft de OS), commit inicial y push a `github.com/barrcarballo/frameIt` (main).
- **Deploy a Vercel — decisión:** el sitio es estático puro (HTML/CSS/JS sin build step), deploya directo. `server.py` NO corre en Vercel (hosting serverless, no procesos persistentes) — el QR queda deshabilitado ahí por ahora (falla gracefully, sin romper la página) y se sigue probando completo en local. `getUserMedia` en cambio funciona MEJOR en Vercel que en local, porque Vercel es HTTPS (contexto seguro nativo).
- **Compartir a Instagram vía QR:** se agregó `GET /galeria` en `server.py` — una página HTML mínima con la foto, un botón "Compartir" (Web Share API: `navigator.share` con un `File`, deja elegir Instagram entre las apps del celular) y un link de descarga directa como fallback. `POST /api/upload-photo` ahora devuelve `{"url": "/galeria"}` en vez de la ruta directa a la imagen — no hizo falta tocar `app.js`, ya arma la URL del QR con lo que le devuelve el server. Se preserva la política del brief (QR → galería, no deep-link directo a Stories) porque el share pasa primero por esa página.
- **Generador de marcos por IA (`tools/`):** herramienta de admin, no corre en el kiosco.
  - `tools/frame-prompts.json`: prompts guardados por temática ("default", "boda", "corporate"), 6 por set.
  - `tools/generate_frames.py`: lee un set de prompts, llama a la API de imágenes de OpenAI (`gpt-image-2.5-sunburst`, `background="transparent"`, `output_format="png"`, `size="1536x1024"`) y guarda los PNG en `assets/frames/` (temática "default") o `assets/frames/<tema>/` (con `--apply` para copiarlos sobre los que usa la UI). Requiere `pip install openai` + `OPENAI_API_KEY` en el entorno — la key nunca toca el frontend ni el kiosco, el script se corre a mano una vez antes del evento.

### Decisiones tomadas
- **Generación de marcos: offline/pre-generada, no en vivo.** Se corre el script una vez antes del evento; la cabina sigue funcionando sin depender de internet estable durante el uso real, y no hay costo de API por cada foto que se saca.
- **Proveedor de imágenes: OpenAI.** Elegido por el usuario entre OpenAI / Stability / "otro".
- **Parámetros de la API verificados en vivo** (no de memoria, por las dudas de que hubieran cambiado): `background="transparent"` + `output_format="png"` para fondo transparente; tamaños tipo `1536x1024` (landscape) / `1024x1536` (portrait) / `1024x1024`. El modelo vigente al momento de esta sesión es `gpt-image-2.5-sunburst` (reemplazó a `gpt-image-1`) — queda como una sola constante en el script por si OpenAI lo vuelve a renombrar.

### Pendientes
- **Correr `tools/generate_frames.py` con una API key real** — todavía no se generó ningún marco nuevo, el script está armado pero sin probar contra la API de verdad (no tengo key del usuario).
- Si se quiere soportar múltiples temáticas DESDE la UI (hoy el script las genera pero la cabina solo lee `assets/frames/` fijo), hace falta un selector de temática en la UI — no estaba pedido, queda anotado.
- Resto de pendientes de sesiones anteriores sigue abierto: pantalla 08 Agradecimiento, cámara real vía OpenCV/v4l2 en la Pi, galería web pública real con analytics, compresión de assets.

### Fix: QR funcional en Vercel (mismo día, segunda parte de la sesión)
El usuario deployó a Vercel y el QR mostraba "No se pudo generar el QR" —
esperado, server.py no corre ahí. Se armó una segunda implementación del
mismo endpoint, específica para Vercel:
- `package.json` (`"type":"module"`, dependencia `@vercel/blob`).
- `api/upload-photo.js`: función serverless de Node. Guarda la foto en
  **Vercel Blob** (`put()`, `access:"public"`) en vez de disco — el
  filesystem de las funciones de Vercel no persiste entre pedidos, a
  diferencia de `uploads/` en local. Devuelve `{"url": "/galeria.html?photo=<url del blob>"}`.
- `galeria.html` (estático, en la raíz): misma UI/lógica que el `/galeria`
  de `server.py` (foto + botón "Compartir" con Web Share API + descarga),
  pero toma la foto de un query param en vez de una ruta fija.
- `js/app.js` no se tocó — ya arma la URL del QR con lo que le devuelva
  `/api/upload-photo`, sea cual sea el backend detrás.
- **Pendiente del lado del usuario:** crear un Blob store en el proyecto
  de Vercel (Storage → Create Database → Blob) para que exista
  `BLOB_READ_WRITE_TOKEN` — sin eso, `api/upload-photo.js` va a fallar
  igual. No probado todavía contra un deploy real.

**Actualización — probado en Vercel real, 2 bugs encontrados y arreglados:**
1. El diálogo de Vercel para crear el Blob store ya no agrega
   `BLOB_READ_WRITE_TOKEN` por defecto (cambió desde que se escribió la doc)
   — hay un checkbox separado "Add a read-write token env var" que hay que
   tildar a mano, más elegir Access: **Public** (por defecto viene Private).
2. `composeFinalImageBlob()` tenía un bug real: el logo quedaba montado
   sobre el borde del mat en vez de ir afuera, debajo (`footerSpace` estaba
   restado de la altura reservada DEL mat, no sumado como espacio aparte).
3. El usuario pidió que la imagen descargable tuviera el mismo efecto de
   abanico (2 tiras rotadas 13.49°/-16.71°, una oscurecida, otra con
   sombra) que ya se ve en pantalla — se reescribió para dibujarlo en
   canvas con `ctx.rotate()` + `ctx.filter`/`ctx.shadow*`, replicando la
   misma matemática de bbox rotado que ya se usaba en CSS.
   **No verificado visualmente por mí** (sin forma de renderizar canvas en
   esta sesión) — pendiente que el usuario confirme cómo quedó.

**Actualización — confirmado por el usuario, ajustes finos:**
- Imagen compartible aprobada tras 3 vueltas: tiras más grandes (stripW
  40%→48% del canvas), logo más abajo (margen inferior 15%→10%→5% de
  EXPORT_H, respetando la safe-zone de IG Stories), y resolución subida a
  **1080×1920** (la real de IG Stories — antes 640×1138 se veía pixelado a
  pantalla completa).
- Tira de atrás corregida para matchear Figma de verdad: mat **bordó**
  (no blanco) + overlay negro al 69% sobre cada foto (no un filtro de
  brillo genérico) — arreglado tanto en el canvas como en el CSS vivo de
  las pantallas 6/7, para que no diverjan.

### Marcos por IA — resultado final
El billing de la API de OpenAI generó fricción real (cuenta de API
separada de ChatGPT Plus, sin crédito cargado) — en vez de eso, se generaron
los 6 marcos **a mano en ChatGPT** (el usuario ya paga Plus) a partir de
referencias "aesthetic" que mandó (perlas, encaje, gemas, marco ovalado
vintage, estrellas holográficas, corazones). `tools/frame-prompts.json`
se actualizó con esos prompts reales.

**Gotcha real encontrado:** las imágenes generadas se veían con el centro
**negro** en la vista previa del chat — parecía que la transparencia no
había funcionado. Se verificó con Pillow (`im.getpixel()`, histograma de
alpha) que el archivo real **sí tenía canal alpha válido** (gradiente suave
de 0 a ~250, feathered edge) — el negro era solo un artefacto de cómo se
renderizó la vista previa que llegó al chat, no un problema del archivo.
Lección: ante una imagen "rota" a simple vista, verificar el archivo real
(`file`, Pillow) antes de asumir que hay que regenerar o cambiar de enfoque.

Los 6 PNG finales se redimensionaron de 1536×1024 a 1024px de ancho y se
optimizó la compresión PNG — bajó el peso total de `assets/frames/` de
12MB a 3.5MB sin pérdida visible de calidad (ver el otro pendiente de
performance en Pi 3, parcialmente resuelto acá).

### Marcos: landscape para preview, cuadrado solo para la foto final
El usuario corrigió el enfoque: no reemplazar un set por otro, sino tener
**los dos** — `assets/frames/*.png` (landscape, como estaban) para la vista
previa grande de las pantallas 3/4, y `assets/frames/square/*.png` (1:1,
los generados en la vuelta anterior) usados SOLO dentro de `capturePhoto()`
al componer la foto final (que es casi cuadrada). `capturePhoto()` pasó a
ser `async` para poder cargar el marco cuadrado correspondiente
(`preloadSquareFrame`, con caché y precarga apenas se entra a "capturing",
para no sumar latencia perceptible al momento de la captura).

### Selector de filtros (B&N, sepia, vintage, analógico)
Overlay flotante de 4 circulitos en la esquina de la cámara (pantalla 3),
sin ocupar espacio fijo de layout (la pantalla ya estaba al límite de
espacio vertical). Cada filtro es un string de CSS `filter` (`FILTERS` en
app.js), reusado tal cual en 3 lugares: los circulitos de preview (cada uno
con su propio `<video>` mostrando el mismo stream), el `<video>` grande de
cámara, y `ctx.filter` en el canvas al componer la foto final — el canvas
2D acepta la misma sintaxis que el CSS `filter`, así que es una sola
definición por filtro sin duplicar lógica. El filter se aplica solo a la
foto, no al marco (se resetea antes de dibujarlo encima).

### Live Photo en Preview (primer intento: boomerang — descartado)
Primer intento: boomerang real (adelante+reversa, frame-by-frame vía
`requestVideoFrameCallback` + recodificado con `MediaRecorder` sobre un
canvas). El usuario aclaró que no era lo que pedía — quería algo tipo
**Live Photo de iPhone**: un clip natural de ~1s antes + ~1s después del
flash, sin rebote/reversa. Se reescribió más simple y liviano:

1. `startLiveRecording()` — arranca `MediaRecorder` DIRECTO sobre el
   `MediaStream` de la cámara (sin tocar frames ni canvas) 1 segundo antes
   del flash de la última toma (`startCountdown` ahora acepta un `onTick`
   para engancharse ahí).
2. `stopLiveRecording()` — corta la grabación ~1s después del flash,
   produce un `Blob` webm y lo deja listo en `session.liveUrl`.
3. Mismo toggle "Foto"/"Live" en Preview que antes, solo cambió cómo se
   arma el clip — bastante más liviano para la Pi 3 al no procesar frame a
   frame.

**Alcance de esta vuelta:** solo grabación + revisión en Preview. Conectar
la Live Photo al QR/Instagram (hoy `/api/upload-photo` y `/galeria` solo
manejan la foto estática) queda pendiente — toca el servidor de subida en
los dos lados (local y Vercel) y las páginas de galería.

### Corrección: la vista "Live" reusa la misma tira, no un video aparte
La primera implementación de la UI mostraba la Live Photo en un `<video>`
standalone (`#livePhotoPreview`) que tapaba toda la tarjeta `.print-strip`
al togglear. El usuario corrigió: la tarjeta (mat, marco, logo) tiene que
seguir siendo la misma, y lo único que cambia es el contenido de las
celdas de foto. Se sacó el elemento standalone y se agregó
`fillPrintStripLive()`, que llena el mismo contenedor `#printStripPhotos`
con `<video>` en loop por celda (1 o 3 según el modo) en vez de `<img>` —
con el marco cuadrado y el filtro superpuestos igual que en la foto
estática. `setPreviewView()` ahora solo decide qué función usa para llenar
ese contenedor compartido.

### Corrección: un clip Live por toma, no el de la última repetido
En modo tira, `startLiveRecording`/`stopLiveRecording` solo grababan
alrededor del flash de la ÚLTIMA toma, y `fillPrintStripLive` repetía esa
misma URL en las 3 celdas. El usuario corrigió: cada celda tiene que
mostrar el Live correspondiente a SU propia foto. Se pasó de
`session.liveUrl` (string) a `session.liveUrls` (array, mismo orden que
`capturedPhotos`): ahora se grava un clip por cada toma (arranca 1s antes
de cada flash, corta 1s después — nunca se superponen porque la pausa
entre tomas es más larga que ese margen), y `fillPrintStripLive` itera el
array en vez de repetir una sola URL. El toggle "Live" se habilita recién
cuando `liveUrls.length === capturedPhotos.length`, para no mostrar una
tira a medio completar.

### Compartir la Live Photo (video de 10s) desde Entrega
Hasta ahora la Live Photo solo se podía ver en Preview; el usuario pidió
poder compartirla también, con la misma terminación visual que la foto
final (fondo elegido + tira/polaroid con marco y logo horneados) y que
dure 10s reales al compartirse (los clips grabados son de ~2s cada uno).

- `composeFinalVideoBlob()`: mismo canvas de `composeFinalImageBlob` pero
  animado — dibuja fondo + abanico + logo en un loop de `requestAnimationFrame`
  (cada celda muestra su `<video>` correspondiente, en loop), grabado con
  `MediaRecorder` sobre `canvas.captureStream()` durante 10000ms exactos.
  `drawRotatedStrip` se generalizó para aceptar tanto `<img>` como `<video>`:
  para los videos aplica el filtro CSS y el marco cuadrado ahí mismo (el
  clip crudo no los tiene horneados, a diferencia de la foto) y los espeja
  (MediaRecorder grabó el stream crudo de la cámara, no la versión
  espejada que se ve en pantalla). Se extrajo `computeExportLayout()` con
  la geometría del abanico/logo para que la foto y el video usen exactamente
  el mismo layout sin duplicar los números mágicos.
- `uploadAndRenderQr()`: sube la foto primero y muestra el QR de una
  (como antes); la Live Photo final se compone/sube en paralelo SIN
  bloquear ese QR (tarda ~10s en grabarse) — si sale bien, regenera el QR
  en el mismo lugar agregando el link del video.
- Los endpoints de subida (`api/upload-photo.js`, `api/upload-video.js`
  nuevo, y `server.py` local) ahora devuelven la URL cruda del archivo
  subido en vez de armar ellos mismos el link de `/galeria` — así el
  frontend combina foto+video en un solo QR (`/galeria.html?photo=...&video=...`)
  sin que los dos endpoints se conozcan entre sí. Se sacó el `GALLERY_HTML`
  embebido que tenía `server.py` (duplicaba `galeria.html`) a favor del
  archivo estático único, igual que en el deploy de Vercel.
- `galeria.html`: toggle Foto/Live (solo aparece si llegó `&video=`),
  compartir/descargar según cuál esté activa.

**Riesgo conocido, sin validar todavía:** componer 10s de video en vivo
(canvas + `MediaRecorder`, con `ctx.filter` corriendo en cada frame) es
bastante más pesado que la foto estática — falta probarlo en la
Raspberry Pi 3 real, no solo en desktop.

**Ajuste:** al principio el QR se mostraba solo-foto apenas estaba lista
y se regeneraba ~10s después agregando el video — si alguien escaneaba
antes de esos 10s, el link que se llevaba ya no tenía el toggle Live y
había que volver a escanear. El usuario pidió esperar a tener las dos
opciones antes de mostrar nada: ahora `uploadAndRenderQr()` deja un
indicador "Preparando QR..." en el lugar del QR mientras se componen y
suben la foto y la Live Photo, y recién renderiza un único QR (ya con
`&video=` si salió bien) cuando terminan las dos.

### Fix: Instagram no abría el Live (necesita MP4, no webm)
Al probarlo de verdad, compartir el Live a Instagram tiraba "Content
currently unavailable — Open this on Instagram to share it." Causa real:
`MediaRecorder` en el navegador de la cabina (Chromium) solo graba
contenedores `webm` — no sabe codificar a MP4/H.264 de forma confiable
multiplataforma — e Instagram rechaza `webm` desde su share sheet aunque
el Web Share API del sistema sí deje elegirla como destino (el fallo pasa
adentro de Instagram, no hay manera de detectarlo desde JS).

Se descartó tocar la cabina o el backend para esto (Vercel no tiene
`ffmpeg` disponible por default, y la Pi ya es el cuello de botella de
performance del proyecto). En cambio, `galeria.html` convierte el clip a
MP4 justo antes de compartir, corriendo **en el celular de quien
comparte**: `ffmpeg` compilado a WebAssembly (`@ffmpeg/ffmpeg` +
`@ffmpeg/core`, vía CDN, ~25MB), cargado perezosamente solo la primera vez
que se toca "Compartir" en la vista Live (nunca para la foto, ni solo al
ver/descargar el Live). Mientras convierte muestra "Convirtiendo video
para compartir..."; si la conversión falla (navegador viejo, sin memoria),
cae de nuevo al `webm` original en vez de romper el flujo.

**Ajuste:** el usuario pidió llevar la misma conversión a la descarga
directa del Live (antes solo "Compartir" bajaba MP4, "Descargar Live"
seguía bajando el `webm` crudo). Se intercepta el click de
`downloadLink` solo para la vista Live (la de la foto sigue navegando
directo por el `href`, sin JS de por medio) y reusa la misma conversión
vía `getLiveMp4Blob()` — cacheada en una promesa, así si en la misma
visita se comparte Y se descarga (o se comparte dos veces), no se
convierte dos veces.

### Perf: la conversión a MP4 tardaba mucho (probado en iPhone 14 Pro Max)
ffmpeg.wasm corre sin aceleración de hardware, así que la velocidad de
conversión depende casi directo de la cantidad de píxeles por frame y del
preset de codificación. Dos cambios:

- El canvas que graba la Live Photo final bajó de 1080x1920@24fps a
  720x1280@20fps (`EXPORT_VIDEO_W/H/FPS` en app.js, separado de
  `EXPORT_W/H` que sigue usando la foto) — mismo 9:16, de sobra para
  compartir a Instagram. `computeExportLayout()` se parametrizó para
  aceptar el tamaño de canvas (antes asumía siempre `EXPORT_W/H`), así la
  foto y el video pueden tener resoluciones distintas sin duplicar la
  geometría.
- `webmToMp4()` en galeria.html pasó de preset `veryfast` a `ultrafast`
  (+ `crf 28`), priorizando velocidad sobre compresión/calidad.
- El hint ahora distingue fase: "Cargando conversor de video (primera
  vez)..." mientras baja el WASM (~25MB, una sola vez por visita) vs.
  "Convirtiendo video..." durante la codificación en sí — antes decía lo
  mismo todo el tiempo y parecía colgado.

**Palanca más grande, aplicada después:** ver sección siguiente.

### Perf: ffmpeg.wasm multi-thread (probado de nuevo en iPhone 14 Pro Max)
Con resolución/fps/preset ya bajados, el usuario confirmó que seguía
sintiéndose lento. Se activó el build multi-thread de ffmpeg.wasm
(`@ffmpeg/core-mt`, varios núcleos en paralelo en vez de uno solo), que
necesita que el navegador esté en modo "cross-origin isolated"
(`self.crossOriginIsolated === true`) para poder usar `SharedArrayBuffer`.

- `server.py` y `vercel.json` (nuevo) mandan
  `Cross-Origin-Opener-Policy: same-origin` +
  `Cross-Origin-Embedder-Policy: credentialless`, pero **solo en
  `/galeria.html`** — el resto de la app (incluida la cabina) no los
  necesita y no los recibe. En `server.py` esto va en un `end_headers()`
  sobreescrito que chequea el path.
- Se usó `credentialless` en vez de `require-corp` a propósito: la página
  carga `<img>`/`<video>` apuntando a Vercel Blob (cross-origin) vía `src`
  normal (no `fetch`), y con `require-corp` esas cargas se habrían roto a
  menos que Vercel Blob mande `Cross-Origin-Resource-Policy` (no hay
  control sobre eso). `credentialless` permite esas cargas igual (solo les
  saca credenciales/cookies, que acá no hacen falta).
- `galeria.html` chequea `self.crossOriginIsolated` antes de pedir el core
  multi-thread; si es `false` (headers no llegaron, navegador viejo) o si
  falla la carga del core `-mt`, cae sola al build single-thread de
  siempre vía `try/catch` — nunca puede romper nada, en el peor caso queda
  exactamente como estaba antes de este cambio.

**Todavía sin confirmar:** falta que el usuario pruebe de nuevo en el
iPhone real para saber si el salto de velocidad fue suficiente.

### Perf: conversión server-side (resolvió de raíz, probado localmente)
Seguía lento incluso con multi-thread. El usuario propuso bajar el
`.webm` crudo y que la gente lo suba a mano a Instagram — pero eso no
arregla el problema real (Instagram tampoco abre `.webm` al subirlo
manualmente, solo movería el error de "ahora" a "más tarde y más
confuso"). La solución de raíz: convertir UNA sola vez, en el servidor,
con `ffmpeg` nativo (sin el overhead de correr dentro de un navegador vía
WebAssembly) — justo al subir el video desde la cabina, durante la espera
que ya existe en "Preparando QR...".

- `server.py`: si hay `ffmpeg` en el PATH (`shutil.which`), `/api/upload-video`
  corre `convert_webm_to_mp4()` (subprocess, libx264 preset `veryfast`,
  `crf 23`) y devuelve la URL del `.mp4` resultante. Sin `ffmpeg`
  instalado, o si la conversión falla (`subprocess.CalledProcessError`),
  cae al `.webm` crudo de siempre — nunca rompe el upload. Imprime un
  aviso al arrancar si no encuentra `ffmpeg`.
- `galeria.html`: si `&video=` ya apunta a un `.mp4` (`videoIsMp4`, regex
  sobre la URL), compartir/descargar es directo — ffmpeg.wasm ni se toca,
  ni se descargan sus ~25MB. Si sigue siendo `.webm` (servidor sin
  `ffmpeg`), cae al flujo anterior (conversión en el celular) tal cual.
- `api/upload-video.js` (Vercel) queda SIN tocar a propósito — Vercel no
  tiene `ffmpeg` nativo disponible en sus funciones serverless sin
  empaquetar un binario aparte (riesgo real de pasarse del límite de
  tamaño del plan Hobby), y el usuario todavía no probó esto en la
  Raspberry Pi real. Por ahora el deploy de Vercel sigue con la
  conversión client-side (más lenta, pero funcional).

**Validado localmente:** instalado `ffmpeg` con `brew` (ojo: en esta Mac
tuvo que compilar Python desde cero como dependencia, tardó varios
minutos — en la Pi con `apt install ffmpeg` debería bajar un binario
precompilado, mucho más rápido). Probado con un webm sintético
(`ffmpeg -f lavfi`) contra `/api/upload-video`: sube, convierte a h264
720x1280 en el momento, `/galeria.html` lo sirve con
`Content-Type: video/mp4` correcto.

**Pendiente:** instalar `ffmpeg` en la Raspberry Pi real (`sudo apt
install ffmpeg`) y confirmar el flujo completo ahí — todavía no probado
fuera de esta Mac.

### Deploy en la Raspberry Pi real (primera vez) + perf: fondos a JPEG

Primer deploy del proyecto en la Pi real (`miniphotobooth`, Debian
trixie/aarch64). `ffmpeg` ya estaba instalado (`apt` lo actualizó), con
`libx264` habilitado — el fix server-side de la sección anterior quedó
confirmado en el hardware final, no solo en la Mac.

Al probar `index.html` desde el celular contra la Pi por Wi-Fi, la carga
inicial iba muy lenta. Diagnóstico: `assets/img/` pesaba 16MB, con
`bg-02.png` solo en 4.3MB — no por resolución (apenas 1152×2048), sino
por formato: eran PNGs (sin pérdida) para fondos tipo foto/textura, donde
PNG es la peor opción posible. Esto ya estaba anotado como pendiente
desde antes, nunca se había hecho.

Nota aparte: este test específico (celular por Wi-Fi) no refleja 1:1 el
caso real — en el kiosco, Chromium corre en la propia Pi (`localhost`),
sin el salto de red. Pero los 16MB los sigue teniendo que servir la SD
card local igual, así que la optimización vale la pena de todas formas.

**Fix:** re-encodeadas a JPEG con `sips` (quality 85-88) las que no
tienen transparencia real (`bg-01`, `welcome-bg`, `booth-photo`,
`photo-placeholder`) — confirmado con `sips -g hasAlpha` + inspección
visual antes de tocar nada. `bg-02` también (el canal alfa estaba
presente pero sin transparencia real usada). `bg-03` se probó pero
quedó más pesado en JPEG que en PNG (88K → 220K) — es un patrón de
pocos colores con bordes duros (estrellas), ahí JPEG pierde contra la
compresión sin pérdida de PNG; se dejó como estaba.

Resultado: `assets/img/` de 16MB a 9MB (-44%), sin pérdida visible.

Como `bg-03` quedó en un formato distinto al resto, los 3 lugares de
`js/app.js` que armaban la ruta a mano (`` `assets/img/${session.background}.png` ``)
ya no podían asumir `.png` fijo — se agregó `BACKGROUND_EXT` (mapa
id→extensión) y un helper `backgroundSrc(id)` que arma la ruta correcta
según el fondo elegido. `index.html` (los 3 swatches, `welcome-bg`,
`photo-placeholder`, `booth-photo`) actualizado a las nuevas rutas.

**Pendiente:** seguir probando el flujo completo (Live Photo → QR →
`.mp4`) ya en la Pi real, con la carga de `index.html` ahora más liviana.

**Update:** la compresión de imágenes sola no alcanzó — `index.html`
seguía "tardando mucho" en cargar desde el celular contra la Pi. Causa
real: `server.py` usaba `socketserver.TCPServer` (una sola conexión a la
vez, sin threads) + HTTP/1.0 por default (sin keep-alive) — con ~70
assets propios en `index.html`, cada uno abría su propia conexión TCP en
fila. Fix: `http.server.ThreadingHTTPServer` (stdlib, Python 3.7+, no
suma dependencias) + `protocol_version = "HTTP/1.1"` en el handler.
Validado localmente con `curl` (segunda request reusa conexión,
`time_connect: 0`) y confirmado en la Pi real: carga rápida.

Trampas no obvias en el deploy a la Pi real (quedan documentadas para la
próxima vez):
- El hostname `.local` (mDNS/Bonjour) resultó inestable por Wi-Fi —
  cuando falla conviene probar directo con la IP (`hostname -I` en la
  Pi).
- iCloud Private Relay (iOS) muestra un cartel "This Connection Is Not
  Private" al entrar a un `http://` plano — no es un error real, hay que
  tocar "Show IP Address" para continuar (o desactivar Private Relay
  para esa red en Ajustes).
- Safari interpreta una IP pelada sin protocolo como intento de HTTPS —
  hay que escribir la URL completa con `http://` y el puerto (`:8080`).

### Fix: QR a localhost, log_message roto, y <video> sin Range requests

Tres bugs más encontrados durante el primer test end-to-end en la Pi real
(hasta acá todo se había probado o en la Mac, o parcial en la Pi):

1. **QR apuntaba a `localhost`**: el kiosco navega a `localhost:8080` a
   propósito (lo necesita `getUserMedia`), pero `renderExportQr` armaba
   el link con `location.origin` — para el celular de un invitado,
   "localhost" es su propio loopback, no la Pi. Fix: `GET /api/host-info`
   en `server.py` (IP LAN real vía socket UDP truco) + `getGalleryOrigin()`
   en `app.js`, con fallback a `location.origin` (así Vercel sigue igual).

2. **`log_message` explotaba en cualquier error HTTP** (confirmado con el
   404 de `/favicon.ico`, que el navegador pide solo): el filtro hacía
   `"POST" in args[0]`, pero en un error `args[0]` es un `HTTPStatus`, no
   un string — `TypeError`. No tumbaba el server entero (`socketserver`
   atrapa la excepción por request), pero sí cortaba esa conexión y
   llenaba el log de tracebacks. Fix: chequear `isinstance(args[0], str)`
   antes de filtrar.

3. **El Live se descargaba bien pero no se veía en la preview de
   `/galeria.html`**: Safari (y la mayoría de navegadores) reproduce
   `<video>` pidiendo el archivo en pedazos vía header `Range`, no de una
   sola vez como una descarga — `SimpleHTTPRequestHandler` lo ignora por
   completo y siempre manda el archivo entero con `200`, confirmado con
   `curl -H "Range: ..."` devolviendo igual Content-Length que sin el
   header. Fix: `send_head()` override que responde `206 Partial Content`
   con el rango pedido. Primer intento tuvo DOS bugs propios: (a) el
   caso sufijo `bytes=-500` (RFC 7233: "los últimos 500 bytes") se
   calculaba mal, lo trataba como si pidiera "hasta el byte 500"; (b) la
   respuesta 416 (rango inválido) no mandaba `Content-Length` — bajo
   HTTP/1.1 con keep-alive eso deja al cliente colgado para siempre
   esperando el cierre de una conexión que nunca llega (reproducido y
   confirmado con `curl --max-time`). Ambos corregidos y validados con
   `curl` (rango simple, sufijo, open-ended, e inválido) antes de subir.

**Decisión aparte:** no se le va a agregar HTTPS a la Pi local. El botón
"Compartir" (Web Share API) también exige contexto seguro — sin HTTPS,
los invitados van a ver siempre el fallback de "descargá y compartí
manual" (ya probado, anda bien). Un certificado autofirmado sería peor
UX que el warning actual de Private Relay, y HTTPS real necesitaría
dominio público + exponer la Pi a internet — no vale la pena para un
kiosco de evento local.

**Pendiente:** seguir probando el flujo completo en la Pi con estos tres
fixes — todavía no se confirmó un ciclo 100% limpio de punta a punta
(foto + Live grabados con cámara real → QR → celular → Live con preview
Y compartir/descargar, todo en una sola pasada sin errores).

### Fix: el Live se descargaba bien pero no reproducía en el `<video>` — causa real

El fix de Range requests (arriba) era necesario pero no suficiente: con
`Range` andando, el Live seguía sin reproducir en Safari — ahí apareció
un ícono de "no se puede reproducir" en vez de quedar en blanco (gracias
a agregar `controls` al `<video>` como red de seguridad, commit
`c9285b2`), confirmando que el archivo SÍ llegaba pero Safari lo
rechazaba.

Diagnóstico con `ffprobe -show_streams` sobre el `.mp4` real (no uno de
prueba): `r_frame_rate=2000/1` — el contenedor declaraba **2000 fps**,
un valor absurdo. Eso llevaba a `ffmpeg`/libx264 a elegir
`level=60` (H.264 Level 6.0, pensado para 8K) al convertir, muy por
encima de lo que soporta el decoder de hardware de un iPhone/iPad —
Safari se niega a reproducirlo en `<video>`, aunque Fotos (con otro
camino de decodificación, más tolerante) sí podía abrirlo.

Causa raíz: el webm crudo que graba `MediaRecorder` desde el canvas
(ver `composeFinalVideoBlob` en `app.js`) trae un timing de frames poco
confiable — un VP9 con `tbr`/`tbn` de "1k" en vez del fps real — y
`convert_webm_to_mp4` en `server.py` no forzaba un fps de salida, así
que heredaba directamente esa rareza.

**Fix:** agregado `-r 20` (constante `LIVE_VIDEO_FPS`, debe coincidir
con `EXPORT_VIDEO_FPS` de `app.js`) al comando de `ffmpeg`. Validado
re-convirtiendo el webm real de una sesión que había fallado: antes
`level=60` / `r_frame_rate=2000/1`, después `level=31` / `r_frame_rate=20/1`
— y confirmado reproduciendo bien en el `<video>` del celular real.

**Con esto los cuatro bugs de esta sesión de testing quedaron resueltos
y confirmados en la Pi real**: QR a localhost, `log_message` roto, sin
soporte de Range, y el Level de H.264 absurdo.

**Confirmado:** ciclo 100% limpio de punta a punta en la Pi real (sin
reemplazar archivos a mano) — cámara real → Live grabado → QR → celular
→ Live con preview Y compartir/descargar, todo andando. Primer deploy
real de FrameIt queda validado.

(Nota aparte, no relacionada al código: en medio de las pruebas el VNC
de la Pi dejó de conectar — resultó ser un lío de tres servidores VNC
distintos (`x11vnc`, RealVNC, `wayvnc`) compitiendo por el mismo puerto,
preexistente, no causado por nada de esta sesión. Un `sudo reboot` lo
resolvió.)

### Aclaración: "cámara real vía OpenCV/v4l2" ya no es un pendiente

Las menciones viejas en esta bitácora de "reemplazar `getUserMedia` por
el feed real de la webcam USB vía OpenCV/v4l2" asumían, sin confirmar,
que el hardware final podía ser el módulo de cámara CSI de la Pi (que sí
necesita un puente extra para aparecer como dispositivo estándar). Con
el hardware confirmado como **webcam USB**, eso no aplica: `getUserMedia`
en Linux ya habla con v4l2 por debajo para una webcam USB — no hay nada
que reemplazar. Este punto queda cerrado, no es un pendiente real.

### Fix de raíz al lag: certificado HTTPS propio, Safari directo sin VNC

Toda la noche del 2026-11-03/04 se intentó mitigar el lag táctil/de
cámara sentido por VNC (compresión, resoluciones, cable Ethernet) sin
éxito real — porque la causa de fondo nunca fue de red ni de
configuración de `x11vnc`: era que la Pi tenía que renderizar Chromium
(cámara + filtros) Y codificar video para VNC al mismo tiempo, dos
tareas de CPU compitiendo por los mismos núcleos.

**La solución real:** sacar el VNC/Chromium-local de la ecuación por
completo. La única razón por la que existía ese armado (Pi headless +
Chromium local + VNC al iPad) era que `getUserMedia` exige "contexto
seguro" (HTTPS o `localhost`), y el iPad entrando directo por HTTP a la
IP de la Pi no calificaba.

Implementado:
- `server.py` ahora levanta un segundo listener HTTPS (puerto 8443, ver
  `start_https_server()`), en paralelo al HTTP de siempre (puerto 8080,
  sin cambios — los invitados por QR/`/galeria.html` nunca lo tocan).
- Certificado propio generado a mano con `openssl` (SAN con el hostname
  `miniphotobooth.local`, `localhost`, la IP LAN y `127.0.0.1`), guardado
  en `ssl/cert.pem` + `ssl/key.pem` (gitignored — es por dispositivo/Pi,
  no se versiona).
- `GET /cert.pem` sirve el certificado (nunca la clave — `ssl/key.pem`
  está bloqueado explícitamente tanto en `do_GET` como en `send_head`,
  para que ni un `HEAD` confirme que existe) con
  `Content-Type: application/x-x509-ca-cert`, el único MIME type que
  hace que iOS lo reconozca como perfil instalable desde Safari.
- En la iPad del kiosco (device fijo y propio, NO un invitado random):
  se instaló el certificado como perfil de confianza (`Ajustes → General
  → VPN y gestión de dispositivos` + `Ajustes → General → Información →
  Configuración de confianza de certificados`, activando el toggle).
  Esto es seguro de hacer en un dispositivo propio y dedicado — la
  decisión de NO hacer esto para invitados (ver sección anterior) seguía
  aplicando solo a ellos.

**Validado en la iPad Pro 12.9" (3ra gen)**: `https://<ip-pi>:8443/`
carga sin warning de certificado, `getUserMedia` funciona (contexto
seguro real, sin VNC), y la usuaria confirmó "anda sin lag" — tocar
botones y la cámara en vivo responden normal, sin el retraso que había
por VNC.

**Gotchas encontrados armando esto:**
- `Content-Type: application/x-pem-file` NO alcanza para que iOS ofrezca
  "Instalar perfil" — hace falta específicamente
  `application/x-x509-ca-cert`.
- El puerto 8443 solo entiende HTTPS — una URL con `http://` (aunque sea
  por autocompletado de Safari metiendo una sugerencia vieja) tira un
  error de protocolo confuso ("se solicitó una URL HTTP aunque solo se
  admite HTTPS"). El autocompletado de Safari fue la causa de varios
  falsos negativos durante el debug — escanear un QR generado al vuelo
  (con el mismo `js/vendor/qrcode.min.js` del proyecto) evitó el problema
  por completo.
- Al correr `python3 server.py | tee archivo.log` sin `-u`, Python
  bufferea la salida por bloque en vez de por línea (stdout no es una
  terminal) — parece que el programa no imprime nada, pero solo está
  retenido. Usar `python3 -u` cuando se redirige/tubea la salida.
- `ThreadingHTTPServer` ya bindea y escucha en el constructor; envolver
  `httpd.socket` con `ssl.SSLContext.wrap_socket(..., server_side=True)`
  después de construir el server anda bien igual — el socket subyacente
  sigue siendo el mismo file descriptor, confirmado con
  `ss -tlnp` mostrándolo escuchando en 8443.

**Pendiente para consolidar esto:**
- Si la IP de la Pi cambia (DHCP), el certificado deja de ser válido
  para esa IP — usar `https://miniphotobooth.local:8443/` (el hostname
  SÍ está en el SAN) en vez de la IP pelada evita este problema, o fijar
  una reserva DHCP para la Pi en el router.
- Con esto funcionando, ya no hace falta Chromium corriendo en la Pi ni
  VNC para el USO REAL del kiosco (la iPad entra directo) — VNC queda
  solo como herramienta de administración/debug, no como parte del flujo
  normal. Falta decidir si conviene "Agregar a pantalla de inicio" en la
  iPad para que abra sin barra de Safari (pantalla completa real).

### Webcam USB vía relay WebRTC (HTTPS directo rompía la cámara)

Al mover el kiosco a Safari directo (sección anterior), apareció un
problema de fondo que no se había anticipado: `getUserMedia` SIEMPRE usa
las cámaras del dispositivo donde corre el navegador. Antes (VNC),
Chromium corría EN la Pi y veía la webcam USB. Ahora que Safari corre en
la iPad, `getUserMedia` ahí solo ve las cámaras DE LA IPAD — no hay forma
de que una Web API acceda a un dispositivo USB enchufado en otra máquina
de la red. Confirmado en la práctica: la app empezó a usar la cámara
propia del iPad en vez de la webcam de la cabina.

**Solución:** `webcam_relay.py` (nuevo, proceso y puerto aparte de
`server.py`) — un servidor WebRTC que abre la webcam vía v4l2 en la Pi y
la transmite en vivo. `js/app.js` (`getCameraStream()`) intenta conectar
ahí primero (`RTCPeerConnection`, señalización por `POST /offer` en
HTTPS, sin STUN/TURN porque los dos dispositivos están en la misma LAN);
si falla, cae a `getUserMedia` normal (así sigue sirviendo para
desarrollo en la Mac sin el relay corriendo). El resto de la app no se
entera de la diferencia — ambos caminos terminan en un `MediaStream`
normal.

Usa `aiortc` + `aiohttp` — primera vez que el proyecto rompe la regla de
"solo stdlib" (ver docstring de `webcam_relay.py`), justificado porque
reimplementar WebRTC a mano no es viable. Instalado en un venv aparte
(`.venv-webrtc/`, gitignored) — en la Pi (ARM64/aarch64), `pip install
aiortc aiohttp` bajó wheels precompilados sin compilar nada nativo
(gracias a piwheels.org + manylinux), mucho más rápido de lo que se temía
después de la experiencia con `ffmpeg` compilando Python desde cero.

**Ajuste de calidad/rendimiento (requirió tres iteraciones, con
`v4l2-ctl --list-formats-ext` y `top` como herramientas de diagnóstico):**
1. Sin especificar `input_format`, v4l2 abre en YUYV (crudo) por
   default — y esta webcam en YUYV a 1280x720 solo soporta hasta 10fps
   (confirmado con `v4l2-ctl --list-formats-ext -d /dev/video0`), aunque
   se pidieran 30. Fix: `input_format: "mjpeg"` explícito (la cámara
   comprime en MJPG a nivel de hardware, soporta 1280x720 a 30fps reales
   en ese formato).
2. A 1280x720/30fps el proceso de Python (decodificar MJPG + recodificar
   a VP8 para WebRTC) usaba 316% de CPU (de 400% disponibles en los 4
   núcleos) — saturaba la Pi y generaba delay por backlog. Bajar a 24fps
   ayudó poco (281%, delay seguía notándose). Bajar la resolución a
   960x720 fue la palanca real: 182% de CPU, fluido de verdad — el costo
   de codificar escala con la cantidad de píxeles, no tanto con el fps.
3. Pedido de más resolución sin perder fluidez: la cámara no tiene un
   tamaño intermedio entre 960x720 y 1280x720 (tamaños discretos de UVC,
   no continuos). Se probó 1280x720 a 18fps como compromiso — quedó
   fluido en la práctica (confirmado por la usuaria), aunque la medición
   de CPU dio más alta de lo esperado (309%, más que a 24fps) — una sola
   lectura de `top -bn1` no es muy confiable, no se investigó más a
   fondo dado que el resultado subjetivo ya era bueno.

**Configuración final:** `VIDEO_SIZE = "1280x720"`, `VIDEO_FRAMERATE =
"18"`, `input_format: "mjpeg"` — en `webcam_relay.py`.

**Pendiente:** correr `webcam_relay.py` junto con `server.py` de forma
más prolija (hoy se lanzan a mano en terminales SSH separadas) — evaluar
un `systemd` service o un script que levante ambos. También falta probar
qué tan estable es el relay en una sesión larga (el código actual cierra
la conexión anterior al llegar una nueva, pensado para un solo viewer a
la vez — no probado con reconexiones repetidas tipo recargar la página
muchas veces seguidas).

### QR sin depender del Wi-Fi de los invitados (modo nube, branch aparte)

Surgió al preparar un uso fuera de casa: si la Pi genera su propia red
Wi-Fi aislada (para no depender del Wi-Fi del lugar), los invitados
tendrían que conectarse a ESA red para poder escanear el QR — un paso
extra que hoy no existe, y con riesgo de que iOS desconecte solo al
detectar "Wi-Fi sin internet".

**Fix:** `UPLOAD_TO_CLOUD = True` en `server.py` — la foto y el Live (ya
convertido a MP4 si hay `ffmpeg`) se reenvían al deploy de Vercel de este
mismo proyecto (`upload_to_vercel()`, con `urllib` de la stdlib, sin
librerías nuevas) en vez de (o además de) guardarse solo local. Se suben
a Vercel Blob a través de los endpoints que YA existían
(`api/upload-photo.js`, `api/upload-video.js`) — no hizo falta integrar
el SDK de Blob en Python. `/api/host-info` ahora devuelve el origin de
Vercel en vez de la IP local cuando el modo nube está activo, así el QR
apunta a `/galeria.html` público — cualquier invitado lo abre con sus
propios datos, sin estar en ninguna red compartida con la Pi. La Pi sí
necesita su propia salida real a internet para poder subir los archivos
(no es "cero red", es dejar de depender de compartir red con los
invitados). Si la subida falla (sin internet, Vercel caído), cae sola a
la URL local de siempre — mismo criterio de "nunca romper el flujo" que
el resto del proyecto.

**Bug encontrado y arreglado de paso:** `api/upload-video.js` tenía el
nombre de archivo y el `Content-Type` fijos en webm — si la Pi le manda
un MP4 ya convertido, quedaba mal etiquetado (`galeria.html` decide si
hace falta re-convertir mirando la extensión de la URL, así que un MP4
guardado como `.webm` se re-convertía al pedo en el celular de quien
comparte). Ahora la extensión y el `Content-Type` en Blob dependen del
`Content-Type` real de la subida.

**Validado en un deploy preview de Vercel** (branch `feature/qr-cloud-upload`,
protección SSO desactivada temporalmente para poder probar sin sesión de
navegador): `server.py` local → sube foto y video (convertido a MP4) →
Vercel Blob devuelve URLs con la extensión correcta → `/api/host-info`
devuelve el origin de Vercel. Probado también el fallback: con una URL
de Vercel inválida a propósito, las subidas caen a la URL local sin
errores.

**Confirmado en uso real** (demo fuera de casa, invitados escaneando
desde sus propios datos móviles) y mergeado a `main` — branch
`feature/qr-cloud-upload` borrada.

### Ajustes de diseño (loading del QR, @handle, centrado de la polaroid)

- Pantalla de Entrega: mientras se sube la foto/Live, el texto ahora
  queda centrado dentro del recuadro del QR (antes quedaba arriba a la
  izquierda, sin centrar) y rota entre varias frases cada 2.5s
  (`QR_LOADING_PHRASES` en `js/app.js`), con un spinner CSS arriba (ver
  `.qr-spinner`, puro CSS, sin librerías).
- Instagram cambiado de `@frameit` a `@frameit_ar` (pantalla de Entrega y
  el texto que arma `shareCurrent()` en `galeria.html`).
- `computeExportLayout()`: en modo "single" (1 foto) la polaroid ahora se
  centra verticalmente en el canvas de exportación (antes quedaba
  descentrada) — la tira de 3 fotos NO se tocó, sigue con su
  posicionamiento original (ya estaba bien). El logo de FrameIt queda
  siempre del mismo tamaño en los dos modos (antes escalaba con el ancho
  de la tira, y en "single" salía más grande que en la tira de 3).

### Arranque automático con systemd (server.py + webcam_relay.py)

`systemd/frameit-server.service` y `systemd/frameit-webcam.service`
(nuevos) — instalados y habilitados en la Pi
(`/etc/systemd/system/`, `systemctl enable --now`). Antes había que
entrar por SSH y correr `python3 server.py` / `python3 webcam_relay.py`
a mano en terminales separadas cada vez que se prendía la Pi — ahora
arrancan solos al boot, y si alguno se cae, `Restart=on-failure`
(3s) lo reinicia solo. SSH/VNC quedan solo como herramientas de
administración, no como paso obligatorio para usar el kiosco.

**Validado con un reinicio real** (`sudo reboot`): los tres servicios
(server.py en 8080/8443, el relay de webcam en 8444) respondieron
correctamente después del reboot sin que nadie entrara por SSH a
levantar nada a mano.

### Más ajustes de diseño + sonido

- "Volver a intentarlo" (pantalla Preview) iba directo a `capturing`, que
  dispara la cuenta regresiva sola apenas se entra — ahora vuelve a
  `selection` (la pantalla anterior), para que la persona elija
  marco/filtro y arranque la captura ella misma cuando esté lista.
- Las 6 miniaturas de marco "readonly" de la pantalla `capturing` eran
  `<img>` con una foto de referencia fija (`booth-photo.jpg`) — se
  pasaron a `<video>` igual que en `selection`, así el código existente
  de `initCamera()` (que ya asignaba el stream a `.frame-thumb-photo`)
  las reconoce solo y muestran la cámara en vivo.
- `galeria.html`: agregado el isologo arriba y un recordatorio
  "No te olvides de etiquetarnos @frameit_ar" antes de los botones de
  Compartir/Descargar.
- **Sonido**, tres momentos:
  - Beep en cada número de la cuenta regresiva (Web Audio API,
    sintetizado — tono simple, sin archivo).
  - Clic de obturador al capturar. Primer intento sintetizado (ruido
    filtrado, dos golpes tipo "clac") — no convenció a la usuaria
    después de varias iteraciones a ciegas (sin forma de escuchar el
    resultado yo mismo para ajustar). Se resolvió con un archivo de
    audio real (`assets/audio/shutter-click.mp3`, provisto por la
    usuaria) en vez de seguir sintetizando — mucho más confiable.
  - Acorde ascendente de dos notas (A5→E6) cuando el QR termina de
    renderizarse — sintetizado, sin archivo, funcionó bien al primer
    intento (más simple de acertar a ciegas que el clic mecánico).

**Lección:** para sonidos simples/genéricos (beeps, chimes), sintetizar
con Web Audio API a ciegas funciona razonablemente bien. Para sonidos
que necesitan un carácter específico y reconocible (como un clic de
cámara real), conviene pedir un archivo real en vez de iterar a ciegas —
no hay forma de escuchar el resultado del lado del agente para ajustar
con criterio.

### Fix: demora en pedir la cámara en deploys sin relay (Vercel)

En Vercel (y cualquier deploy sin `webcam_relay.py` corriendo), la app
igual intentaba conectarse primero al relay de la webcam antes de caer a
`getUserMedia` local — sin un timeout corto en ese intento, la demora
real llegaba a varios segundos (hasta el timeout de 8s pensado para
esperar el video UNA VEZ que el relay ya contestó, no para la conexión
inicial). Se agregó un `AbortController` con 2.5s de timeout solo para
el `fetch` inicial al relay — en la Pi (donde el relay sí existe y
contesta en bien menos de un segundo, confirmado en pruebas anteriores)
no cambia nada; en deploys sin relay, cae mucho más rápido a la cámara
propia del dispositivo.

### Sesión del 2026-12-04: clic de obturador en iOS + filtros no se aplicaban

Dos bugs reportados por la usuaria, resueltos en la misma sesión (y una
causa raíz de infraestructura que explicó por qué costó tanto probarlos).

**1. El clic de obturador no sonaba en la iPad** (sí en la Mac). Causa:
iOS Safari exige que un elemento `<audio>` se reproduzca al menos una
vez dentro de un gesto de usuario DIRECTO (un tap real, no un timer)
para "desbloquearlo" — sin esto, cuando `playShutterClick()` se dispara
desde la cuenta regresiva (un `setInterval`, no un gesto directo), iOS
lo bloquea en silencio con `NotAllowedError`. Los sonidos de Web Audio
API (beep, QR listo) no tienen este problema — por eso esos sí sonaban
y el clic no. Fix: `unlockShutterAudio()`, llamado en el primer toque
real de toda la sesión (pantalla de bienvenida) y de nuevo en el botón
"Capturar" (más cerca en el tiempo, con más margen para que el archivo
ya esté cargado).

**2. Los filtros (B&N, sepia, vintage, analógico) no se aplicaban a la
foto capturada** (el marco sí, el filtro no — ni en modo 1 foto ni en
tira de 3). Confirmado en consola:
`document.createElement('canvas').getContext('2d').filter` devuelve
`undefined` en esta versión de Safari — **esa versión de Safari no
soporta `ctx.filter` para nada**, así que asignarle un string en
`capturePhoto()` no hacía nada, en silencio (por eso el filtro se veía
bien en la cámara en vivo, que usa un `filter` CSS normal sobre el
`<video>`, pero no en la foto capturada, que dependía de esta propiedad
del canvas). Fix: reimplementado el filtro a mano con operaciones de
píxel sobre `ImageData` (`applyManualFilter`, `MANUAL_FILTER_OPS`) — las
mismas 5 combinaciones de `FILTERS`, replicando las fórmulas estándar de
grayscale/sepia/saturate/contrast/brightness/hue-rotate (verificadas con
un script aparte: identidad en los extremos de cada operación). Se
detecta `typeof ctx.filter === "string"` una sola vez por captura; si es
soportado, sigue usando `ctx.filter` como siempre, sin cambios para esos
navegadores. **Pendiente:** `drawRotatedStrip()` (el Live exportado)
tiene la misma dependencia de `ctx.filter` para los clips de video — no
confirmado todavía si sufre el mismo problema ahí (no reportado, pero es
el mismo código no soportado); parchearlo ahí es más complejo porque el
dibujo pasa por un canvas rotado/trasladado.

**La causa de fondo que complicó diagnosticar los dos:** la Pi llevaba
**8 commits atrasada** sin que nadie lo notara — `git pull` parecía
andar pero en realidad fallaba en silencio, bloqueado por un cambio sin
commitear en `server.py` (alguien había editado `VERCEL_BASE_URL`
directo en la Pi en vez de hacer pull, en su momento — resultó ser
idéntico al commit `dd91876` que ya existía en el historial). Mientras
esto no se resolvió, CUALQUIER fix que se pusheara nunca llegaba a
probarse de verdad, dando la falsa impresión de que los fixes "no
andaban" cuando en realidad nunca se habían ejecutado. Se detectó
comparando los números de línea de un error en consola contra el
archivo actual (no coincidían) y confirmando con `curl` directo contra
la Pi (`Last-Modified` de hace semanas). Se resolvió con
`git checkout -- server.py` (descartar el cambio redundante) + `git pull`
limpio.

**Lección para el futuro:** si un fix pusheado "no se nota" después de
varios intentos de `git pull` + reinicio, verificar PRIMERO
`git status`/`git log` en el servidor real (¿está behind? ¿hay cambios
sin commitear bloqueando el merge?) antes de asumir que es caché del
navegador o un bug en el código nuevo — much más rápido de descartar que
seguir iterando a ciegas sobre un código que ni siquiera se está
ejecutando.

**De paso:** se agregó `Cache-Control: no-cache, no-store, must-revalidate`
en `server.py` para `.html`/`.js`/`.css` (no para imágenes/fuentes/audio,
que sí se benefician de cachear) — Safari en iOS fue particularmente
agresivo cacheando `app.js` incluso con "hard refresh" manual, así que
esto evita que un problema de caché real se sume a confundir el
diagnóstico la próxima vez.

### Botones "Volver al inicio" / "Necesito más tiempo" en Entrega

Agregados en el hueco entre el handle de Instagram y la cuenta
regresiva (`.export-actions`, mismo componente `.btn` que ya usa
Preview). "Volver al inicio" llama a `showScreen("welcome")` directo.
"Necesito más tiempo" solo llama a `resetIdleTimer()` — no hace falta
reiniciar `startExportCountdown()` aparte, ese timer ya corre en loop
leyendo el mismo `idleDeadline` global que `resetIdleTimer()` actualiza,
así que el texto en pantalla se ajusta solo en el próximo tick (1s).
Confirmado funcionando en la Pi real.

### Filtros tampoco se aplicaban al Live exportado (video, no la foto)

Era el "pendiente" que había quedado anotado arriba: `drawRotatedStrip()`
—la función que compone los clips de video dentro del canvas de
grabación del Live— tiene la misma dependencia de `ctx.filter` que
`capturePhoto()`, y en esta Safari sigue siendo `undefined`. Se
confirmó que sí afectaba al video exportado (se veía bien en la vista
previa en vivo porque esa usa `filter` CSS sobre el `<video>`, pero no
en el archivo final que se descarga al escanear el QR).

Fix: igual estrategia que en la foto (operaciones de píxel a mano), pero
acá el dibujo pasa por un canvas ya rotado/trasladado
(`ctx.translate(cx,cy); ctx.rotate(rad)`), y filtrar píxeles rotados a
mano sería mucho más complicado. Solución: un canvas intermedio chico
SIN rotar (`filterBufferCanvas`, creado una sola vez y reusado) donde se
dibuja el frame del video, se le aplica `applyManualFilter()` ahí (con
ejes normales), y recién ese resultado ya filtrado se compone sobre el
canvas rotado con un `drawImage()` común — `drawImage` respeta la
transformación vigente del contexto destino, así que no hace falta
lidiar con la rotación en el paso del filtro. Mismo gate de siempre:
`typeof ctx.filter === "string"`, cero cambio de comportamiento para
navegadores que sí lo soportan.

De paso, como el canvas de grabación nunca se muestra en pantalla (no
está en el DOM), no tenía sentido redibujar (y filtrar, el paso más
caro) a la frecuencia nativa de `requestAnimationFrame` (~60fps) cuando
`MediaRecorder` solo captura a `EXPORT_VIDEO_FPS` (20) — se agregó un
throttle simple por tiempo (`lastDrawTime`/`frameIntervalMs`) para no
hacer el trabajo de más.

## Sesión — SD card muerta, reinstalación completa de la Pi

La SD card original falló a nivel físico (se caía del bus ante cualquier
lectura sostenida — confirmado con `e2fsck -n` fallando con
"Device not configured" a los pocos bloques, no corrupción lógica).
Diagnosticado desde la Mac: ni Wi-Fi ni Ethernet directo al router
mostraban la Pi en la red (ping, ARP, barrido de toda la subred), con
las luces del puerto Ethernet encendidas — descartaba capa física de
red y apuntaba a que el sistema nunca llegaba a levantarla.

**Reinstalación completa:**
- SD nueva, Raspberry Pi OS Lite (64-bit) vía Raspberry Pi Imager, con
  hostname `miniphotobooth`, usuario `barbarac`, Wi-Fi y SSH
  preconfigurados en las opciones avanzadas del Imager (para no
  necesitar pantalla/teclado en la Pi).
- `git clone` del repo, certificado HTTPS regenerado a mano con
  `openssl` (mismo SAN: hostname + localhost + IP LAN + 127.0.0.1 — la
  IP cambió de `.12` a `.11` porque no había reserva DHCP, solo config
  manual vieja).
- Venv `.venv-webrtc` + `pip install aiortc aiohttp` — instaló todo
  desde wheels precompilados de piwheels.org, sin compilar nada.
- Servicios systemd copiados desde `systemd/` y habilitados.
- Perfil de certificado reinstalado en la iPad (el viejo quedó
  apuntando a una clave que ya no existe).

**Gotcha post-reinstalación:** el Live (cámara USB) mostraba la cámara
de la iPad en vez de la de la Pi. `/dev/video0` (hardcodeado en
`VIDEO_DEVICE`, `webcam_relay.py`) ya no era la webcam — con el kernel
nuevo, los nodos `bcm2835-codec`/`bcm2835-isp` se numeraron distinto y
corrieron a la Logitech C920 a `/dev/video1`. El fetch desde la app
(`https://.../8444/offer`) nunca llegaba a loguear nada en el
servidor porque el error pasaba en el momento de abrir la cámara del
lado del relay, no en la red (confirmado paso a paso: certificado
confiado, CORS/preflight bien manejado en `cors_middleware`, puerto
abierto — lo único que quedaba era el dispositivo). Se encontró con
`v4l2-ctl --list-devices`.

**Fix para que no se repita:** cambiado a
`/dev/v4l/by-id/usb-046d_HD_Pro_Webcam_C920_8A71F62F-video-index0` —
symlink estable por vendor+modelo+serial que `udev` mantiene fijo sin
importar el orden de carga de los drivers, en vez de depender del
número `/dev/videoN` que puede volver a cambiar en cualquier próximo
reinicio o reinstalación.

**Segundo gotcha, después de arreglar el dispositivo:** la webcam seguía
cayendo a la cámara local de la iPad. Confirmado con el inspector de
Safari (iPad por cable): `AbortError: Fetch is aborted` /
`timeout esperando el video del relay` — el pedido real SÍ llegaba a la
Pi, pero el timeout del fetch en `getWebcamViaRelay()` (2.5s, pensado
para cuando NO hay relay corriendo y hay que caer rápido a la cámara
local) era muy corto para lo que tarda la Pi real en abrir la webcam UVC
y negociar el SDP. Subido a 6s (y el timeout total de espera del video,
de 8s a 12s, para dejar margen después de un fetch lento).

**Tercer gotcha:** con el timeout arreglado, el fetch llegaba bien pero
`pc.ontrack` nunca disparaba (timeout de 12s esperando el video, sin
ningún error en el servidor — una petición exitosa no deja rastro en
el log). Causa: la Pi tenía DOS interfaces de red activas a la vez
(Wi-Fi + el cable Ethernet que habíamos conectado antes para
diagnosticar la red, y que quedó enchufado). Con las dos arriba,
`aiortc` junta candidatos ICE de ambas interfaces y la negociación se
confunde — desconectando el cable Ethernet (dejando solo Wi-Fi, como
fue siempre) se resolvió. Webcam funcionando de nuevo.

**Resumen de la cadena completa de hoy:** SD corrupta → reinstalación
completa → `/dev/video0` ya no era la webcam (symlink por-id) → timeout
de fetch muy corto para la Pi real → webcam con conexión USB floja
(se desconectaba sola, confirmado con `dmesg`) → doble interfaz de red
confundiendo ICE. Cinco causas distintas, todas tapando a la siguiente.

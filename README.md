# La web del taller

Una sola página, sin servidor y sin base de datos: son archivos sueltos que se
abren en cualquier móvil. El carrito no cobra nada; junta lo que elige el cliente
y lo manda por WhatsApp con el pedido ya escrito.

---

## 1. Lo primero de todo: tu número de WhatsApp

Abre `js/config.js` y cambia esta línea:

```js
whatsapp: '34600000000',
```

El número va con el 34 delante, **sin** el `+`, sin espacios y sin guiones.
Si tu móvil es el 611 22 33 44, queda `'34611223344'`.

En ese mismo archivo están el nombre del negocio, la dirección del taller,
el horario y los enlaces a Facebook o Instagram. Cambia lo de la derecha del
`=` y guarda; no hace falta tocar nada más.

### La reserva del 20 %

También en `config.js`:

```js
reserva: 20,
```

Es el tanto por ciento que se adelanta para reservar la pieza. Cambias ese
número y se actualiza solo en los tres sitios donde sale: el aviso de arriba
del catálogo, el apartado de encargos a medida y el resumen del pedido, donde
además se calcula la cantidad exacta sobre el total del carrito.

---

## 2. Poner tus fotos

Las cuatro fotos que mandaste ya están puestas, tanto en la galería de trabajos
como en las fichas de las mesas. Las piezas pequeñas (tabla, cuenco, banco,
estante) siguen con dibujos provisionales. Para poner más fotos:

1. Mete tus fotos en la carpeta `img/`. Que sean **.jpg**, apaisadas y de
   1200 píxeles de ancho más o menos. Menos de 300 KB cada una, que si no la
   web tarda en abrir en el móvil.
2. Abre `js/datos.js` y en cada pieza cambia la línea de la foto:

   ```js
   foto: 'img/mesa-comedor.svg',     →     foto: 'img/mi-mesa.jpg',
   ```

Lo mismo con la galería de trabajos, al final del archivo `datos.js`.

**Un consejo:** fotos con luz de día, el mueble completo y el fondo despejado.
Una foto buena vende más que cualquier cosa que haga la web.

### Las fotos de Facebook

De tu página de Facebook no se pueden descargar automáticamente. Ábrela en el
móvil, guarda las fotos en el carrete y mándamelas, o ponlas tú en `img/` como
arriba. Cuantas más mesas distintas, mejor: es lo que más vende.

---

## 3. Cambiar precios, medidas o piezas

Todo está en `js/datos.js`. Cada pieza es un bloque entre llaves `{ }`.

- **Cambiar un precio:** busca `precio: 2400` y pon el tuyo.
- **Añadir una medida:** copia una línea de `medidas` y cámbiale la etiqueta
  y el precio. El precio de la ficha cambia solo según lo que elija el cliente.
- **Añadir una pieza:** copia un bloque entero, pégalo debajo y cámbiale los
  datos. Ojo con dejar la coma entre bloque y bloque.
- **Quitar una pieza:** borra su bloque entero, de `{` a `},`.

### Las categorías del catálogo

Arriba del todo de `datos.js` está la lista `CATEGORIAS`: son los apartados del
catálogo (Mesas, Sofás y mecedoras, Dormitorio, Objetos), en el orden en que
salen en la página. Cada pieza lleva una línea `categoria:` con el id de su
apartado.

- **Añadir un apartado** (por ejemplo «Escritorios»): copia un bloque de
  `CATEGORIAS`, ponle un `id` nuevo sin espacios ni tildes, su título y su
  nota; luego pon ese mismo id en el `categoria:` de las piezas que vayan ahí.
- **Cambiar el orden:** mueve los bloques de `CATEGORIAS` de sitio.
- Un apartado que se quede sin piezas **no sale** en la web, así que puedes
  dejarlo preparado hasta que tengas fotos.

Los precios de ahora son **de ejemplo**. Pon los tuyos antes de publicar.

---

## 4. Publicar la web

Esta carpeta es la web entera. Para que la vea la gente, GitHub Pages es gratis
pero **solo en repositorios públicos**, así que va en uno aparte (como hiciste
con `agendabus-avisos`):

1. En GitHub: **New repository** → nombre `raiz-y-veta` → **Public** → crear.
2. **Add file → Upload files** y arrastra todo lo que hay dentro de esta carpeta
   (`index.html`, y las carpetas `css`, `js`, `img`, `qr`). Commit.
3. **Settings → Pages** → Source: *Deploy from a branch*, rama `main`,
   carpeta `/ (root)`. Guardar.
4. A los dos o tres minutos la web responde en:

   **https://mariofdez86-hue.github.io/raiz-y-veta/**

Esa es la dirección a la que apuntan los QR de la carpeta `qr/`. Si le pones
otro nombre al repositorio, hay que volver a generar los QR.

### Si algún día quieres dominio propio

Compra el dominio (unos 12 € al año) y, en vez de reimprimir las pegatinas,
deja en el repositorio `raiz-y-veta` un `index.html` que reenvíe al dominio
nuevo. Los QR ya pegados en las mesas seguirán funcionando.

---

## 5. Las pegatinas y los QR

En la carpeta `pegatinas/` hay dos diseños: la **pegatina redonda** de marca
(50 mm, el sello con el nombre alrededor) y la **etiqueta con QR** de 90 × 52 mm,
para pegar en las piezas y en las mesas de muestra.

### Para imprimir en casa o en la copistería

| Archivo | Para qué |
|---|---|
| `pegatinas/pegatinas-para-imprimir.html` | Ábrelo en el navegador y dale a imprimir. Hoja 1: 15 redondas. Hoja 2: 8 etiquetas con QR. |
| `pegatinas/pegatinas-raiz-y-veta.pdf` | Lo mismo ya en PDF. |

Pide **papel adhesivo A4** (en cualquier copistería lo tienen, y en papelerías
se vende por paquetes). Imprime al **100 %**, sin «ajustar a la página». Las
redondas van alternadas oscuras y claras para que veas cuál te gusta más; la
clara lleva un filo finísimo para saber por dónde cortar.

### Para una imprenta de internet

| Archivo | Para qué |
|---|---|
| `pegatinas/pegatina-redonda-oscura-56mm.pdf` | La redonda oscura, lista para subir. |
| `pegatinas/pegatina-redonda-clara-56mm.pdf` | La misma en claro. |
| `pegatinas/pegatina-redonda-imprenta.html` | El archivo del que salen esos dos PDF. |

La página mide 56 × 56 mm porque lleva **3 mm de sangre** por cada lado: el
corte va a **50 mm de diámetro**. Cuando pidas pegatinas redondas, esa es la
medida que tienes que decirles.

### El QR suelto

| Archivo | Para qué |
|---|---|
| `qr/qr-grande.png` | El QR solo y en grande, por si lo pones en un cartel. |
| `qr/qr.svg` | El que sale en la propia web. |
| `qr/etiquetas-para-imprimir.html` | Las etiquetas viejas, en blanco y negro. Siguen valiendo para una impresión rápida. |

Antes de pegar nada, **escanea una pegatina con tu propio móvil** y comprueba
que abre la web.

---

## 6. Qué archivo es cada cosa

```
index.html              la página
css/estilos.css         colores, tipografías y colocación
js/config.js            TUS DATOS (whatsapp, nombre, horario)
js/datos.js             EL CATÁLOGO (piezas, precios, fotos)
js/app.js               carrito y pedido por WhatsApp
js/mesa3d.js            la mesa que gira (archivo empaquetado, no se toca)
js/mesa3d.fuente.js     el código legible de la mesa, por si hay que cambiarla
img/                    las fotos y los archivos del logo
qr/                     los QR y las etiquetas para imprimir
octavillas/             las octavillas para los buzones: para la imprenta y para casa
pegatinas/              las pegatinas redondas y las etiquetas con QR
CNAME                   el dominio raizyveta.es (no lo toques)
```

Si alguna vez hay que cambiar la mesa 3D, se edita `js/mesa3d.fuente.js` y se
vuelve a empaquetar con:

```bash
npx esbuild js/mesa3d.fuente.js --bundle --minify --format=esm --outfile=js/mesa3d.js
```

---

## 7. El logo

El sello es el testero de un tablón: los anillos del tronco, con el corazón
descentrado como en la madera de verdad, y a la derecha la franja maciza de la
corteza, el canto vivo. Ya está puesto en la cabecera de la web, en el icono de
la pestaña y en las ocho etiquetas del QR.

En `img/` tienes los archivos sueltos para la imprenta, el vinilo o quien os
haga el hierro de marcar:

| Archivo | Para qué |
|---|---|
| `logo-marca.svg` | **El bueno para imprenta.** El sello solo, en vector, color nogal. Se agranda lo que haga falta sin pixelarse. |
| `logo-marca-claro.svg` | El mismo en color lino, para fondos oscuros. |
| `logo-completo.png` | Sello y letras juntos, 2331 px de ancho, fondo transparente. |
| `logo-completo-claro.png` | El mismo en claro, para fondos oscuros. |
| `logo-marca.png` | El sello solo en PNG, 1200 px, por si os piden PNG. |
| `icono.svg` | El icono de la pestaña del navegador. |
| `icono-180.png` | El icono para cuando alguien guarda la web en la pantalla de su móvil. |

Cuatro reglas y ya:

- **Un solo color siempre.** Nunca con sombra ni con degradado.
- **Aire alrededor:** deja libre a los lados lo que mida el sello de alto.
- **Tamaño mínimo:** 10 mm impreso. Por debajo se empasta.
- **No lo estires.** Se agranda y se achica guardando la proporción.

Las letras son Alegreya (el nombre) y Archivo (el «taller de madera»). Las dos
son gratuitas y están en Google Fonts, por si alguna imprenta las pide.

---

## 8. Las octavillas para los buzones

Hay **dos modelos** de octavilla: la de las **mesas** y la de **carpintería a
medida**. Y hay dos juegos de archivos, según dónde las imprimas.

### A) Para una imprenta de internet (360imprimir, Printful, Vistaprint…)

| Archivo | Para qué |
|---|---|
| `octavillas/imprenta-mesa-109x152.pdf` | El modelo de las mesas. **Una sola octavilla, 109 × 152 mm.** |
| `octavillas/imprenta-carpinteria-109x152.pdf` | El modelo de carpintería, igual de tamaño. |

Estas imprentas te piden **un archivo por cara y una sola octavilla dentro**, a
la medida exacta del producto. Súbelo tal cual en «Anverso». Si solo imprimes
una cara, en «Reverso» déjalo en blanco; si quieres las dos, sube un modelo en
cada cara.

> **Importante:** no subas el PDF A4 de abajo a una imprenta de internet. El
> A4 lleva dos octavillas por hoja y su programa lo encoge entero dentro de la
> medida del producto: sale partido por la mitad, con la raya de corte en medio.

El color llega hasta el borde y nada escrito baja de **8 mm** del canto, así que
corten por donde corten no se come ni una letra.

**Las octavillas no llevan el teléfono.** La única puerta de entrada es el QR y
`raizyveta.es`; desde la web el botón de WhatsApp ya lleva tu número.

Si la imprenta te pide otra medida (A6 es 105 × 148 mm, A5 es 148 × 210 mm),
dímelo y te saco el PDF con esa medida: es cambiar una línea.

### B) Para imprimir en casa o en la copistería de la esquina

| Archivo | Para qué |
|---|---|
| `octavillas/octavillas-para-imprimir.html` | Ábrelo en el navegador y dale a imprimir. Dos octavillas por folio. |
| `octavillas/octavillas-raiz-y-veta.pdf` | Lo mismo ya en PDF, por si lo llevas en un pendrive. |

Son A5, dos por folio A4: la hoja 1 son dos de las mesas y la hoja 2 dos de
carpintería.

- **En casa:** folio A4 **apaisado**, al 100 % (sin «ajustar a la página») y, si
  la impresora lo permite, **sin márgenes**. Corta por la raya de puntos.
- **En copistería:** pide A5 a color en papel de 150 gramos. Aguanta el buzón
  mucho mejor que el folio normal, y cuesta poco más.

Antes de repartir mil, imprime una y **escanea el QR con tu propio móvil**.

### Para cambiarles el texto o la foto

El texto está en dos sitios, porque son dos archivos distintos:
`octavillas/octavillas-para-imprimir.html` (el de casa) y
`octavillas/para-imprenta.html` (el de la imprenta). Busca el titular que
quieras cambiar y cámbialo ahí mismo; la foto es la línea que pone
`<img src="../img/...">`. Si tocas el HTML, los PDF **no** se actualizan solos:
hay que volver a generarlos, o imprimir directamente desde el navegador.

---

## 9. Cosas que conviene saber

- **No se cobra por la web.** El cliente manda el pedido por WhatsApp y el
  precio final, el plazo y el pago se cierran hablando. Si algún día quieres
  cobrar con tarjeta, hay que añadir una pasarela (Stripe) y eso ya necesita
  cuenta de comercio y comisiones.
- **El pedido se guarda en el móvil del cliente**, así que si cierra la web y
  vuelve, sigue teniendo lo que había elegido.
- **La mesa 3D** se dibuja sola con código, no es un vídeo. En móviles muy
  viejos sale un dibujo de la mesa en su lugar y la web funciona igual.
- **Quien tenga las animaciones desactivadas** en su móvil ve la página entera
  sin que nada se mueva, con todos los textos a la vista.

---

## 10. La skill Hallmark

En `.claude/skills/hallmark/` está [Hallmark](https://github.com/Nutlope/hallmark), una
skill de diseño para agentes de código: 50 temas, reglas de maquetación y un linter
(`sloplint`) que revisa la página en un navegador de verdad antes de darla por buena.

Está puesta ahí a propósito, no es basura del proyecto: cualquier sesión de Claude que
abra este repositorio la carga sola, sin instalar nada. Para usarla se le pide por su
nombre, por ejemplo `/hallmark redesign index.html`. Por su cuenta no toca nada: la
propia skill dice que no se mete en un diseño que ya existe salvo que la llames.

No afecta a la web publicada. GitHub Pages no sirve las carpetas que empiezan por punto,
así que esos archivos no se descargan cuando alguien entra en la página.

Versión 2.0.0, licencia MIT.

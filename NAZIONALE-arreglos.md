# NAZIONALE — Arreglos post-auditoría

Sitio: https://nazionale.vercel.app
Objetivo: dejar la tienda lista para lanzar. Trabajá en orden de fases, probá cada cambio en el navegador (desktop y mobile 375px) y al final recorré el checklist de aceptación.

## Decisiones ya tomadas (no cambiar)

- **No hay pasarela de pago.** "Finalizar compra" abre WhatsApp con el pedido armado.
- **El newsletter se elimina por completo.**
- **"Nosotros" lleva una imagen real** en lugar del hueco del prototipo.
- **Los botines llevan fotos reales** en lugar de los dibujos vectoriales.

## Datos que me tenés que pedir antes de terminar

Si no están en el proyecto, dejá una constante bien visible y preguntame:

| Dato | Dónde se usa | Constante sugerida |
|---|---|---|
| Número de WhatsApp (formato internacional, sin + ni espacios, ej. `5493511234567`) | Checkout, contacto, arrepentimiento | `WHATSAPP_NUMBER` |
| Foto del taller/boutique | Sección Nosotros | `assets/fotos/taller.jpg` |
| Fotos de los botines (frente y perfil de cada uno) | Tarjetas y modal | `assets/fotos/botin-nero-frente.jpg`, `botin-nero-perfil.jpg`, `botin-crema-frente.jpg`, `botin-crema-perfil.jpg` |
| Usuarios reales de Instagram / TikTok / Pinterest | Footer | — |
| Dirección, mail y teléfono reales | Footer y menú mobile | — |

Mientras no estén las imágenes, usá esos nombres de archivo exactos para que solo haya que soltar los archivos en la carpeta.

---

## Fase 1 — Restos del prototipo (Claude Design) y errores de consola

El sitio está exportado de Claude Design y quedaron piezas del editor en producción.

1. **404 por plantillas sin resolver.** Al cargar, el navegador pide URLs literales como `/{{ r.front }}`, `/{{ r.back }}`, `/{{ p.front }}`, `/{{ p.back }}`, `/{{ qvImg }}`, `/{{ c.img }}`, `/{{ toastImg }}`. Esto pasa porque hay `<img src="{{ ... }}">` en el HTML antes de que corra el JS. Solución: que el HTML inicial no tenga `src` con plantillas (renderizar las imágenes desde JS, o usar `data-src` y asignar `src` recién al renderizar).
2. **Error JS repetido:** `TypeError: Cannot read properties of undefined (reading 'gridOn')` en `componentDidUpdate` (lógica evaluada desde `support.js`). Encontrá de dónde sale `gridOn` (es un toggle del editor de diseño) y eliminalo o protegelo. La consola tiene que quedar sin errores.
3. **`image-slot.js` y `<image-slot>`:** es el componente de "arrastrá una imagen" del editor. Reemplazá cada `<image-slot>` por un `<img>` normal y eliminá el script y el pedido a `/.image-slots.state.json` (da 404).
4. Si es viable sin romper nada, sacá también los atributos `data-dc-tpl` y cualquier otra dependencia de `support.js` que sea solo del editor. Si la limpieza completa implica reescribir el sitio (ej. migrar a Vite), **no lo hagas sin consultarme**: primero arreglá 1-3 y contame qué haría falta.
5. Unificá el nombre de la marca en el código: la clave de localStorage es `nationale.cart.v1` pero la marca es **NAZIONALE**. Cambiala a `nazionale.cart.v1` migrando el contenido viejo si existe (leer la clave vieja, guardar en la nueva, borrar la vieja).

## Fase 2 — Checkout por WhatsApp

1. "Finalizar compra" abre `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(mensaje)}` en una pestaña nueva.
2. Mensaje sugerido:

   ```
   Hola NAZIONALE! Quiero hacer este pedido:

   • 2x Remera Curva Sud — Talle M — Rojo — $85.800
   • 1x Botín Stadio Nero — Talle 41 — Negro — $54.900

   Subtotal: $140.700
   Envío: $6.900
   Total: $147.600

   ¿Me pasan los datos para pagar y coordinar el envío?
   ```

   - Usá el precio con descuento si lo tiene.
   - Formato de precios argentino (`$ 42.900`), igual que en el resto del sitio.
   - Mantené la lógica actual de envío ($6.900, gratis desde $150.000).
3. Cambiá el texto del botón a **"Pedir por WhatsApp"** con ícono de WhatsApp. Debajo, en chico: "Te respondemos para coordinar pago y envío."
4. **Eliminá el toast "¡Gracias! Checkout de demostración…"**.
5. Después de abrir WhatsApp **no vacíes el carrito** (el cliente puede volver).
6. Si el carrito está vacío, el botón queda deshabilitado.

## Fase 3 — Talles y carrito

1. **El botón "Agregar" de las tarjetas no puede meter talle M por defecto.** Opciones (elegí la primera si es simple):
   - Al tocar "Agregar" se abre el modal de producto con el selector de talle, o
   - Se despliega una mini fila de talles dentro de la tarjeta.
2. **En el modal, ningún talle viene preseleccionado.** Si se toca "Agregar al carrito" sin talle: marcar el selector en rojo con el texto "Elegí un talle" y no agregar.
3. **Guía de talles real.** El link "Guía de talles" (modal y footer) hoy lleva al footer. Que abra un modal/panel con:
   - Remeras oversize: tabla S / M / L / XL con ancho de pecho y largo (cm).
   - Remeras clásicas: ídem.
   - Botines: tabla 38-43 con largo de plantilla (cm).
   - Usá valores de ejemplo marcados con un comentario `<!-- TODO: medidas reales -->` y avisame que hay que completarlos.
4. El toast "Agregado al carrito" tiene que durar ~4 s y pausarse con hover.
5. Al abrir el carrito o un modal, el fondo se corre unos píxeles porque desaparece la barra de scroll. Compensalo (`scrollbar-gutter: stable` en `html`, o padding-right igual al ancho del scrollbar mientras esté bloqueado).
6. Corregí tildes del carrito: "Envio" → "Envío", "envio gratis" → "envío gratis".

## Fase 4 — Imágenes

1. **Nosotros:** reemplazá el `<image-slot id="chi-siamo-taller">` por `<img src="assets/fotos/taller.jpg" alt="Taller de NAZIONALE en Córdoba">`, manteniendo la forma de arco actual (`object-fit: cover`).
2. **Botines:** reemplazá los SVG/dibujos por las fotos reales (frente y perfil), con el mismo comportamiento que las remeras (perfil en hover y botones Frente/Perfil en el modal).
3. **Fotos de perfil recortadas:** en las vistas de perfil la remera queda cortada en seco contra el borde (tarjeta en hover y vista "Perfil" del modal). Ajustá `object-fit: contain` / `object-position` o el encuadre para que la prenda se vea entera.
4. **Peso:** la página pesa ~4,3 MB. Las 14 PNG de `assets/rack/` pesan 260-390 KB cada una. Convertilas a WebP (con fondo transparente) apuntando a menos de 80 KB cada una; las JPG de `assets/fotos/` también a WebP. Usá `loading="lazy"` en todo lo que esté debajo del primer pantallazo y `width`/`height` explícitos para evitar saltos.
5. **Texto alternativo:** todas las imágenes de producto necesitan `alt` descriptivo (ej. "Remera Curva Sud roja, vista de frente"). Las decorativas llevan `alt=""`. Hoy hay 35 sin `alt`.
6. Si un producto tiene un solo color, **ocultá el selector de color** (el puntito solo). Si un producto tiene una sola vista, ocultá el botón "Frente".

## Fase 5 — Eliminar newsletter

- Sacá el bloque "Newsletter / Novedades del taller, una vez al mes / Tu email / Suscribirme" del footer, con su JS y CSS.
- Reacomodá la grilla del footer para que no quede un hueco (4 columnas: Tienda, Marca, Ayuda, Contacto).

## Fase 6 — Footer, links y legales

1. **Tienda:** dejá solo categorías que existen: Remeras oversize, Remeras clásicas, Botines. Cada link tiene que **aplicar el filtro** correspondiente del catálogo y hacer scroll hasta él. Eliminá Buzos, Camisas, Pantalones y Accesorios.
2. **Marca:** "Talleres", "Sostenibilidad" y "Prensa" no tienen contenido → eliminalos. Dejá "Nosotros".
3. **Ayuda:** Envíos, Cambios, Guía de talles y Preguntas frecuentes abren cada uno un modal/panel con contenido. Usá texto base razonable (envío a todo el país, gratis desde $150.000, cambios sin cargo dentro de 30 días, pedidos por WhatsApp) y marcá con `TODO` lo que tengo que confirmar.
4. **Redes:** que apunten a las cuentas reales (pedímelas). Si no tengo alguna, sacala. Abrir en pestaña nueva con `rel="noopener"`.
5. **Contacto:** sumá "WhatsApp" como link a `wa.me/${WHATSAPP_NUMBER}`.
6. **Legales** (Términos y condiciones, Privacidad, Defensa del consumidor):
   - Cada uno abre un modal/página con texto base marcado `TODO: revisar con abogado`.
   - "Defensa del consumidor" debe incluir el link oficial: https://www.argentina.gob.ar/produccion/defensadelconsumidor/formulario
7. **Botón de arrepentimiento** (obligatorio en Argentina, Res. 424/2020): tiene que estar visible en el footer y llevar a un formulario simple (nombre, email, teléfono, número/fecha de pedido, motivo opcional) que al enviar abra WhatsApp con esos datos armados. Validá los campos obligatorios. Que muestre un mensaje confirmando que se recibió la solicitud.
8. Medios de pago: dejá solo los que de verdad se aceptan. Como el pago se coordina por WhatsApp, preguntame; por defecto "Transferencia" y "Mercado Pago".

## Fase 7 — Textos y coherencia de marca

1. **Nosotros**, reemplazá:
   - "…que queden bien, sean cómodas, lindas y baratas." → "…que queden bien, sean cómodas y duren."
   - Bloque 01 Materiales: hoy dice "100% · Fibras naturales: algodón pima, lino y lana merino", pero los botines son de cuero sintético. Cambiar a algo verdadero, ej. "100% · Algodón peinado en todas las remeras."
   - Bloque 03 Origen: "Todo se produce a menos de 100 km" → dejarlo solo si es cierto; si no, marcar `TODO`.
2. **Modal de producto:** la línea superior duplica la categoría ("OVERSIZE · OVERSIZE · ALGODÓN PEINADO"). Mostrar categoría una sola vez.
3. **Buscador:**
   - Placeholder "Buscar remeras, lino, cashmere…" → "Buscar remeras, botines…".
   - Al abrir el buscador, **poner el foco en el input** automáticamente.
   - Cuando hay búsqueda activa, el título del catálogo pasa a "Resultados para "calcio"", con un botón para limpiar, y el chip "Todo" no debe aparecer como seleccionado.
4. **Título del catálogo según filtro:** "Remeras oversize", "Remeras clásicas", "Botines" en vez de siempre "Todo el catálogo".
5. Menú mobile: "Menu" → "Menú". Revisá el resto del sitio por tildes faltantes.

## Fase 8 — Estética

1. **Paleta:** la etiqueta "NUEVO" es azul y no pertenece a la paleta (crema / negro / rojo / verde). Pasala a negro con texto crema (o rojo de marca). Usá el verde solo como acento mínimo (líneas de bandera).
2. **Tarjetas del catálogo parejas:**
   - El precio va **siempre debajo del nombre** (hoy "Il Calcio" y "Passione" lo muestran al lado).
   - Títulos limitados a 2 líneas con altura reservada, para que todas las tarjetas de una fila midan lo mismo.
3. **Línea "Nata per il Calcio" (Clásicas):** sus fotos tienen otro fondo y encuadre que las oversize. Si no hay fotos nuevas, al menos unificá el fondo de la tarjeta y el tamaño de la prenda dentro del recuadro.

## Fase 9 — Mobile (375px)

1. Íconos de buscar, carrito y menú: área táctil mínima de **44×44 px** (hoy miden 21 px de ancho). Separalos y evitá que la burbuja del carrito se superponga con el ícono.
2. En las tarjetas, el botón "AGREGAR" no puede quedar fijo encima de la foto tapando la estampa: movelo debajo del precio o mostralo solo como ícono chico en una esquina.
3. Modal de producto: la X de cerrar tiene que quedar arriba a la derecha y visible siempre (sticky), no debajo de la foto. El botón de agregar al carrito, sticky abajo.
4. Filtros del catálogo: los chips que no entran quedan ocultos. Agregá un degradé en el borde derecho como señal de que se puede deslizar, o hacé que pasen a dos filas.
5. Textos de 10-11 px (contadores de filtros, etiquetas, cinta superior): subir a mínimo 12 px.

---

## Checklist de aceptación

- [ ] Consola sin errores ni 404 al cargar y navegar todo el sitio.
- [ ] No queda ningún `<image-slot>`, texto "arrastrá una imagen" ni dibujo vectorial de producto.
- [ ] "Pedir por WhatsApp" abre WhatsApp con el pedido completo (productos, talles, colores, cantidades, subtotal, envío, total) y con tildes y símbolos bien codificados.
- [ ] No se puede agregar nada al carrito sin elegir talle.
- [ ] El newsletter no existe más (ni HTML, ni JS, ni CSS).
- [ ] Todos los links del footer llevan a algo real; ninguno cae en `#contacto` sin contenido.
- [ ] El botón de arrepentimiento abre un formulario funcional.
- [ ] Guía de talles abre una tabla.
- [ ] Todas las imágenes de producto tienen `alt`; peso total de la home menor a 1,5 MB.
- [ ] Tarjetas del catálogo de igual altura con el precio siempre abajo.
- [ ] Probado en 375px: íconos de 44 px, modal con X visible, sin scroll horizontal.
- [ ] Lista final de todos los `TODO` que dejaste para que yo complete.

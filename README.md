# Mostrador · Sistema VB (demo de Vincular Business)

Demo para **almacenes, kioscos, autoservicios y comercios de barrio** que venden al consumidor final. Viene armada: no hay que configurar nada para probarla.

**Demo en línea:** https://raveholding.github.io/VB-Demo-mostrador/ · Usuario **ADMIN** · PIN **1234**

- Plan **VB Esencial**: vender (con lector y balanza), caja y cierres, stock, precios y etiquetas de góndola, clientes con libreta (cuenta corriente), Club de clientes y cupones.
- Adicionales que se ven bloqueados, con «Pedir información» por WhatsApp: Combo NFC (tarjetas, lector y sello con el celular), asistente de voz e IA (plan Total) y portero y seguridad. Sin toma de inventario con colectora.
- Sin venta mayorista, sin reparto y sin lectura de facturas con IA (son de los planes superiores).
- Datos de ejemplo de un almacén: 47 productos en 7 categorías, artículos por kilo con PLU para la balanza, clientes con libreta, ventas de los últimos 10 días y de hoy, proveedores con deuda.
- Ticket de 58/80 mm con los datos del comercio (de ejemplo) y la leyenda «Documento no válido como factura».

**Antes de cada presentación:** «↺ Reiniciar demo» (en el ingreso o al pie del menú) borra todo lo cargado en esta demo y vuelve a los ejemplos, fechados hoy. Las otras demos no se tocan: cada una guarda sus datos aparte.

## Versión V27.45 · estética Vincular Business (29/11/2026)
- Barra lateral nueva ordenada en secciones (Ventas y caja, Pedidos y reparto, Productos y stock, Clientes, Equipo, Menú y web, Sistema), sin duplicados, con íconos de color.
- Botones grandes «¿Qué querés hacer?» en el Resumen y punto de venta V3.
- Datos de ejemplo completos: 5 semanas de ventas en horario comercial y **un cierre de caja sellado por día** (corte Z con medios de pago, retiros, pago a proveedor y diferencias de arqueo).
- La app instalada siempre muestra la última versión publicada (sin la copia vieja de 7 segundos).

## Cómo se compila
Sale de la fuente del Sistema VB (repositorio AlmacenRAVE): `sh tools/demos/build-demos.sh <salida>` compila Mostrador, Mayorista y Distribuidora (con `QA=1 POS3=1`). Después, en cada carpeta: `python3 tools/vb_guia.py <clave> index.html` y `python3 tools/vb_post.py <carpeta>` (cierres de ejemplo, Finanzas oculto y service worker).

Desarrollado por **VINCULAR BUSINESS** · Celular (387) 4484132 · https://www.vincularbusiness.com.ar/ · vincularbusiness@gmail.com · *“Tu idea, en buenas manos.”*

## V27.46 · cobros, legales de la web y venta fraccionada (30/11/2026)
- **Vender fraccionado:** en Vender, cada renglón tiene «✂️ Fraccionar»: ¼, ½, ¾, otra fracción, por importe ($) o unidades sueltas del envase (cigarrillos, huevos, caramelos); el precio y el stock se descuentan en proporción.
- **Aviso de transferencias:** cuando una venta o cobro entra por transferencia o QR, el sistema confirma **por voz** y con **notificación** que la plata ya impactó (botón «💸 Cobros» con el historial, voz y notificaciones activables y «Simular transferencia»). En la demo la acreditación es simulada; en el sistema del cliente se conecta con su cuenta de Mercado Pago u otra billetera.
- **Pie de la web:** razón social, CUIT, condición frente al IVA, domicilio y contacto, con el **QR de Data Fiscal (F. 960/D de ARCA)** y el **botón de arrepentimiento** (Res. 424/2020): sin registrarse, entrega un código de identificación al instante y el pedido aparece en «💸 Cobros → Arrepentimientos». Los datos fiscales son de ejemplo.
- Módulo común en `tools/vb_comercio.js` con la configuración `tools/vb_comercio_cfg.js`; se aplica con `python3 tools/vb_comercio.py index.html` (incluido en el armado).

## V27.47 · Escanear con el celular y sin control de edad
- **📷 Escanear** (botón flotante en el panel, en celular y tablet): lee códigos de barras (EAN, Code 128, etc.) y QR con la cámara y escribe el código en el campo que estabas usando (Vender, stock, ticket, patente, DNI, socio, cliente…) y lo confirma con Enter. Si no hay campo elegido usa el buscador de la pantalla. Linterna si el equipo la tiene y carga manual de respaldo. En Chrome/Android usa el lector del navegador; en iPhone carga un lector alternativo.
- **Sin verificación de edad ni horario de venta de alcohol** en la tienda online de las demos (queda solo en AlmacenRAVE). Se aplica en el armado (`vb_comercio.py`); para conservarla: `VB_EDAD=1`. La leyenda legal «Prohibida su venta a menores de 18 años» se mantiene donde hay bebidas alcohólicas (Ley 24.788).

## V27.49 · Botones flotantes ordenados
- Escanear 📷, Cobros 💸, «Cómo probar la demo» 💡 y el Asistente van en **una sola columna** abajo a la derecha, por encima de la barra inferior del celular y de la barra «Ver ticket y cobrar».
- En el celular son botones redondos de 44 px; se esconden mientras se desplaza la pantalla y mientras hay un diálogo abierto, y la página deja espacio abajo para que nada quede tapado. En compu el escáner aparece sólo en equipos táctiles.

## V27.49 · Vender más limpio
- **Renglón compacto:** nombre, cantidad con − y +, precio e importe en una línea; la categoría del renglón se oculta.
- **Fraccionar** aparece sólo en el renglón que estás editando, detrás del botón ✂️ (abierto si el renglón ya está fraccionado).
- **Compu:** el ticket es una columna fija; si hay muchos renglones se desplazan ellos y el **Total y «Cobrar» quedan siempre a la vista**.
- **Más acciones** (presupuesto, envío, ingreso y egreso de efectivo, pantalla del cliente, tickets en espera) plegadas debajo de «Cobrar».
- **Celular:** teclas F1–F12 y rubros en una fila deslizable, sin el texto de ayuda ni los avisos de impresora y lector, y barra «Ver ticket y cobrar» con el total.

## V27.49 · Mismo orden en todas las demos
- Al entrar al panel se abre **Resumen con «¿Qué querés hacer?»** (también en Centro de Salud y Gimnasio, que abrían en su tablero; el tablero sigue primero en su sección).
- El menú usa los mismos nombres: la web pública se llama **Tienda online**, **Carta online** (gastronomía), **Turnero online** (spa y salud) o **Web del gimnasio**; «Launch pad» pasa a **Primeros pasos**; la sección de clientes es **Clientes y fidelidad**; en Salud, **Gestión de caja** va primero en «Ventas y caja».

## V27.49 · Caja del día con movimiento y listas cómodas en el celular
- En la demo, la **caja abierta arranca a la mañana** y las ventas de ejemplo de hoy quedan dentro del turno, con un ingreso y un egreso de ejemplo: «Gestión de caja» muestra ventas, ticket promedio y efectivo esperado en lugar de ceros. Se hace una sola vez por juego de datos de ejemplo y nunca toca ventas reales.
- En el celular, las pestañas de categorías (Stock, Precios…) van en una fila deslizable en lugar de ocupar media pantalla.

## V27.49 · Productos sin foto con ícono
- En Vender, los productos que no tienen foto muestran un **ícono del producto sobre un color suave** (🧉 yerba, 🍷 vino, ⌚ reloj, 🧢 gorra…) en lugar del carrito gris. Si no hay ícono para ese producto, va la inicial. Es sólo visual: no cambia los datos.

## V27.50 · Rediseño de pantallas (30/11/2026)
- Mismo rediseño que Almacén RAVE en todas las pantallas: Inventario de a 60 y en tarjetas en el celular, Caja con botones grandes arriba, Mermas, toda tabla que no entra pasa a tarjetas, ayudas largas plegadas en «ℹ️ Ayuda», notas técnicas fuera de la vista del dueño y sin marcas «[VERIFICAR]».
- Sin notificaciones push ni avisos del navegador (no se pide permiso).
- Se agrega con `python3 tools/vb_diseno.py index.html` (después de `vb_post.py`); el código está en `tools/vb_diseno.js`.

## V27.59 · Fotos en el ticket y Apariencia (01/12/2026)
- En Vender, cada línea del ticket muestra la foto del producto (o su inicial si todavía no tiene foto).
- Configuración → Apariencia: Claro / Oscuro / Sistema con interruptores y «Tamaño de letra» Pequeña / Mediana / Grande (se guarda en cada equipo).

## V27.60 · Demos iguales (01/12/2026)
- Vender ya tenía «⚡ Más vendidos» y tarjetas con foto; ahora las demás demos quedaron iguales.
- El ticket usa el mismo ícono del producto cuando no tiene foto.

## V27.64 · estética final de Vincular Business, planes de la web y elegir el rubro (06/12/2026)
- Diseño negro y naranja como el Punto de Venta gratis; Configuración con secciones a la izquierda y filas con interruptores.
- **Funciones que se prenden y apagan** (Configuración → Funciones): cobros digitales, recargos y descuentos por medio de pago, fiado y cuenta corriente, ticket en espera, precios, verificador y huella.
- **Planes Base · Crecer · Pro · Total** (como la web). Launch pad, Centro inteligente, Estudio de diseño, Cartelera TV, Notificaciones push y Finanzas sólo en Pro y Total; Portero y seguridad opcional desde Pro; asistente de voz e IA sólo en Total. «Módulos» muestra una vista previa de cada plan.
- **Al entrar se elige el rubro** y la demo se arma con sus productos y ejemplos («Cambiar rubro» en el ingreso y en Configuración → Negocio).
- Se arma con `sh tools/demos/armar-demos.sh <salida>` en AlmacenRAVE.

## V27.65 · frente de la tienda online según el rubro (06/12/2026)
- La tienda pública abre con un frente moderno hecho para el rubro elegido: barra con la marca, portada con colores y textos del rubro, beneficios, «Comprá por categoría», «Lo más pedido» con Agregar, «Cómo comprar» y pie con contacto. Abajo sigue la tienda de siempre (mismo carrito y pedido por WhatsApp).

## V27.74 · listas nuevas, Vender con cantidad y acceso por el logo (19/12/2026)
- **Listas** con el diseño nuevo de Vincular Business: «Filtrar», «Columnas» y «Fecha» al lado del buscador, paginado abajo (filas por página), columnas que se ocultan y se recuerdan, iniciales del nombre y botón de WhatsApp.
- **Vender:** se elige el artículo, el cursor pasa a la cantidad y con Enter vuelve a «Buscar». Con el lector de código suma 1 y sigue.
- **Periféricos y ticket:** «¿Qué querés configurar?» baja hasta la sección elegida e interruptores con su forma (balanza).
- **Para entrar al sistema:** doble clic en el logo de la web o «Acceso del equipo»; lo indica una franja chica abajo en la web (se puede cerrar). Sin claves: se elige el usuario.
- **Sin Centro Inteligente** en la demo (es del plan Pro y Total). «Menú y web» con Menú público y Legal.
- Se aplica sobre el `index.html` publicado con `python3 tools/vb_v2.py index.html` (kit en `tools/vb2_kit.js`, armado desde la fuente de AlmacenRAVE).

## V27.76 · misma estética que Almacén RAVE (19/12/2026)
- Rearmada desde la fuente única de AlmacenRAVE (`sh tools/demos/armar-demos.sh` en AlmacenRAVE): barra lateral oscura también en tema claro, listas nuevas, Vender con cantidad, Periféricos, acceso por doble clic en el logo y sin Centro Inteligente, todo ya incluido en la compilación (no hace falta `tools/vb_v2.py`).

# Mostrador · Sistema VB (demo de Vincular Business)

Demo para **almacenes, kioscos, autoservicios y comercios de barrio** que venden al consumidor final. Viene armada: no hay que configurar nada para probarla.

**Demo en línea:** https://raveholding.github.io/VB-Demo-mostrador/ · Usuario **ADMIN** · PIN **1234**

- Plan **VB Esencial** + **Finanzas**: vender (con lector y balanza), caja y cierres, stock, precios y etiquetas de góndola, clientes con libreta (cuenta corriente), Club de clientes y cupones.
- Adicionales que se ven bloqueados, con «Pedir información» por WhatsApp: Combo NFC (tarjetas, lector y sello con el celular), asistente de voz e IA (plan Total) y portero y seguridad. Sin toma de inventario con colectora.
- Sin venta mayorista, sin reparto y sin lectura de facturas con IA (son de los planes superiores).
- Datos de ejemplo de un almacén: 47 productos en 7 categorías, artículos por kilo con PLU para la balanza, clientes con libreta, ventas de los últimos 10 días y de hoy, proveedores con deuda.
- Ticket de 58/80 mm con los datos del comercio (de ejemplo) y la leyenda «Documento no válido como factura».

**Antes de cada presentación:** «↺ Reiniciar demo» (en el ingreso o al pie del menú) borra todo lo cargado en esta demo y vuelve a los ejemplos, fechados hoy. Las otras demos no se tocan: cada una guarda sus datos aparte.

## Versión V27.45 · estética Vincular Business (29/11/2026)
- Barra lateral nueva ordenada en secciones (Ventas y caja, Pedidos y reparto, Productos y stock, Clientes, **Finanzas**, Equipo, Menú y web, Sistema), sin duplicados, con íconos de color.
- Botones grandes «¿Qué querés hacer?» en el Resumen y punto de venta V3.
- **Finanzas habilitado**: cuánto entró y salió hoy, flujo de fondos, a cobrar, a pagar, rentabilidad y vista para el contador.
- Datos de ejemplo completos: 5 semanas de ventas en horario comercial y **un cierre de caja sellado por día** (corte Z con medios de pago, retiros, pago a proveedor y diferencias de arqueo).
- La app instalada siempre muestra la última versión publicada (sin la copia vieja de 7 segundos).

## Cómo se compila
Sale de la fuente del Sistema VB (repositorio AlmacenRAVE): `sh tools/demos/build-demos.sh <salida>` compila Mostrador, Mayorista y Distribuidora (con `QA=1 POS3=1`). Después, en cada carpeta: `python3 tools/vb_guia.py <clave> index.html` y `python3 tools/vb_post.py <carpeta>` (Finanzas, cierres de ejemplo y service worker).

Desarrollado por **VINCULAR BUSINESS** · Celular (387) 4484132 · https://www.vincularbusiness.com.ar/ · vincularbusiness@gmail.com · *“Tu idea, en buenas manos.”*

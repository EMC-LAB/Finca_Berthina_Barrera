# Finca Berthina — Sitio web comercial

Sitio web estático, responsivo y organizado con arquitectura SILO real para **Finca Berthina**, Santiago Cuautlalpan, Tepotzotlán, Estado de México.

## Páginas

- `/` Portada
- `/espacios/` y páginas individuales de jardín, salón, capilla y cocina
- `/galeria/` Fotografías reales del inmueble y de eventos
- `/experiencias/` Nueve tipos de experiencia propuestos; sin tarifas públicas hasta aprobación de Gaby y Edgar
- `/cotizar/` Preparador de mensaje de cotización. **No envía datos a un servidor**.
- `/disponibilidad/` Calendario consultivo. **NO está sincronizado en tiempo real**.
- `/visita-3d/` Maqueta tridimensional interactiva y orientativa, con recorridos conectados (3D por Three.js + esquema alternativo cuando no se descarga la librería), no a escala
- `/contacto/` WhatsApp comercial oficial +52 56 5508 1579, Messenger y enlace telefónico
- `/ubicacion/` Enlace a indicaciones de Google Maps

## Publicación en GitHub Pages

En `Settings → Pages → Build and deployment`, seleccionar `Deploy from a branch`, rama `main`, carpeta `/(root)`, y guardar. El sitio previsto es:

https://emc-lab.github.io/Finca_Berthina_Barrera/

Esta dirección debe comprobarse después de activar GitHub Pages; no se puede asumir que esté publicada antes.

## Foto/branding

Los archivos optimizados están en `assets/img/`. Son fotos proporcionadas por administración. La imagen `brand_cover.webp` es una composición de la portada de Facebook y el `logo.webp` es el emblema de capilla elegido. No se incluyeron áreas residenciales privadas como amenidades. Alberca y habitaciones están excluidas de la venta.

## Cotización y WhatsApp

Número oficial configurado el 18 de diciembre de 2026: **+52 56 5508 1579** (`525655081579` en `assets/js/site.js`). La persona encargada está completando el alta de WhatsApp Business. Los botones de WhatsApp, el contacto flotante, el menú y el formulario de cotización abren un mensaje prellenado mediante `wa.me`. No se utiliza el teléfono de SIE. El formulario opera únicamente en el navegador: no almacena ni envía datos automáticamente a ningún servidor.

## Disponibilidad

GitHub Pages sirve archivos estáticos, así que por sí solo **no soporta cambios instantáneos de ocupación**. `data/reservas.json` solo debe listar fechas aprobadas por administración con anticipo confirmado. Estructura de ejemplo (no agregar reservas inventadas):

```json
{
  "updated_at": "2026-10-24T12:00:00-06:00",
  "confirmed_bookings": [
    {"date": "AAAA-MM-DD", "status": "confirmada", "anticipo": "aprobado"}
  ]
}
```

Para disponibilidad realmente en tiempo real se debe conectar una base de datos con lectura pública filtrada y un panel privado con autenticación, roles, confirmación de depósito y auditoría de cambios. No exponer datos personales ni llaves secretas en frontend.

## Precios

Se retiraron de la **página pública** las tarifas históricas del documento `Presentacion_HDA_BARRERA.pdf`. El catálogo ofrece nueve experiencias sin precios cerrados. Gaby y Edgar deben aprobar precios, aforos, servicios incluidos, plazos y validez antes de comunicar un importe definitivo.

## Operación

Sergio: mantenimiento lunes-sábado 09:00–18:00. Dirección y autorización comercial: Gaby/Edgar con apoyo de Daniel. Personal de eventos, limpieza y servicios especializados se puede contratar externamente.

## Próximas mejoras

- Revisión de aforo y permisos aplicables
- Inventario completo con Sergio, en especial cocina y mobiliario
- Confirmación de contratos, precios y servicios por dirección
- Terminar el alta de WhatsApp Business y configurar etiquetas, respuestas rápidas y horario
- Conectar calendario con backend real y autorización de anticipo
- Video profesional con permisos de uso de imagen
- Recorrido 3D fiel tras levantamiento topográfico y fotos 360°

## Actualización de menú y maqueta

- Menú aprobado de 8 tarjetas accesible al tocar el logo, igual en escritorio y móvil; cada tarjeta enlaza a una página SILO real.
- Maqueta 3D no fotogramétrica, con rutas para autos y senderos peatonales alrededor del jardín, capilla, fuente, alberca sin servicio, baños, pasillo, cocina y salón **conectados**.
- Las dos casas residenciales se representan con material neutro sin datos personales ni botones de reserva.
- La posición exacta de las zonas se ajustará con dron, medidas y evidencias, sin presentarse como plano arquitectónico.
- La página `/contacto/`, el botón flotante y el formulario usan el WhatsApp oficial `525655081579`; WhatsApp Business requiere finalizar su activación.

## Temporada navideña 2026–2027 y actualización comercial

- **Diseño de temporada:** estilo navideño elegante con verde pino, borgoña y dorado; se activa automáticamente del **1 de diciembre al 6 de enero**, según la hora de Ciudad de México. No sustituye las fotografías originales ni promete adornos físicos que no existen.
- **Objetivo comercial:** conseguir de 2 a 3 eventos confirmados para diciembre de 2026 y enero de 2027, sujeto a agenda y a la aprobación de dirección. No se anuncian fechas libres sin validación de administración.
- **SEO:** las páginas incluyen el dato telephone para EventVenue y cache busting de CSS y JS (versión 20261218a).
- **Fuentes de captación:** ficha de Google, página Facebook, WhatsApp Business y sitio comercial. Revisar la ficha antigua **Finca Barrera** y evitar duplicación con **Finca Berthina** antes de publicidad.
- **Pendientes operativos:** aprobación de tarifas, inventario con Sergio, aforos/permisos, políticas de contratos, mantenimiento de césped entre eventos, habilitación de pagos/anticipos y calendario privado con roles.
- **Próximos materiales:** ZIP de nuevas fotos reales y dron para sustituir imágenes y perfeccionar el plano 3D.

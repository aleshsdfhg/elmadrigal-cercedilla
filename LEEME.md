# Web de El Madrigal: cómo publicarla y conectarla con Booking

## Publicación rápida (5 minutos, sin sincronización automática)

1. Entra en https://app.netlify.com/drop (cuenta gratuita).
2. Arrastra la carpeta descomprimida de la web.
3. Netlify te da una dirección pública al momento (puedes cambiarla o añadir un dominio propio).

La disponibilidad se lee de `disponibilidad.json` (copia de Booking del 1 de diciembre de 2026). Para que se actualice sola, usa la opción de GitHub de abajo.


La web es estática: `index.html` y la carpeta `img/`. Se puede alojar gratis en GitHub Pages. La sincronización con Booking se hace con un proceso automático incluido (`.github/workflows/sincronizar-booking.yml`).

## Cómo funciona la sincronización

1. Booking te da un enlace de calendario (formato iCal) con las fechas reservadas.
2. Cada 30 minutos, GitHub descarga ese calendario y lo guarda en la web como `disponibilidad.ics`.
3. La web lee ese archivo y tacha en el calendario los días ocupados.
4. El botón **Reservar en Booking** abre tu anuncio de Booking con las fechas y huéspedes ya elegidos. Así el pago y la confirmación los gestiona Booking, y nunca hay dobles reservas.

Las solicitudes por email o WhatsApp te llegan a ti. Si cierras una reserva directa, bloquea esas fechas en el calendario de Booking y la web se actualizará sola.

## Paso 1: copiar el enlace del calendario de Booking

1. Entra en la Extranet de Booking (admin.booking.com).
2. Ve a **Tarifas y disponibilidad → Sincronizar calendarios**.
3. Pulsa **Exportar calendario** y copia el enlace que termina en `.ics`.

## Paso 2: publicar la web en GitHub Pages

1. Crea una cuenta gratuita en github.com y un repositorio nuevo (por ejemplo `elmadrigal`), público.
2. Sube todo el contenido de esta carpeta, incluida la carpeta oculta `.github`.
3. En el repositorio: **Settings → Pages → Source: Deploy from a branch → main / (root)**. En un minuto la web estará en `https://TU-USUARIO.github.io/elmadrigal/`.

## Paso 3: conectar Booking

1. En el repositorio: **Settings → Secrets and variables → Actions → New repository secret**.
2. Nombre: `BOOKING_ICAL_URL`. Valor: el enlace del paso 1.
3. Ve a la pestaña **Actions**, abre "Sincronizar calendario de Booking" y pulsa **Run workflow** para la primera sincronización.

## Ajustes

Al final de `index.html` está el bloque `CONFIGURACIÓN`:

- `bookingUrl`: enlace a tu anuncio de Booking.
- `calendarios`: puedes añadir otros archivos .ics (por ejemplo, de Airbnb) si los descargas igual.
- `email`, `whatsapp` y `maxHuespedes`.

## Dominio propio (opcional)

Si compras un dominio (por ejemplo `elmadrigalcercedilla.es`), en **Settings → Pages → Custom domain** puedes asignarlo a la web.

## Cobro directo en la web (opcional)

Booking no permite cobrar sus reservas desde una web propia. Para que los huéspedes reserven y paguen aquí sin riesgo de doble reserva, lo recomendable es un gestor de canales (por ejemplo Smoobu): se conecta oficialmente con Booking, cierra las fechas en ambos lados y cobra con tarjeta mediante Stripe.

Cuando lo tengas, copia el enlace de su motor de reservas en `motorReservas` (bloque CONFIGURACIÓN de `index.html`) y aparecerá el botón **Reservar y pagar**. Si pones `precioNoche`, la web mostrará además un precio orientativo según las noches elegidas. `minNoches` fija la estancia mínima (ahora 1 noche, sin máximo).

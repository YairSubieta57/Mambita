# Previa Mamba · Cumple de Yair

Web para confirmar asistencia y recibir la invitación personalizada.

## Editar datos

Todo se cambia al inicio del `<script>` en `index.html`, en el bloque `CONFIG`:

- `fecha`, `hora`, `lugar`: lo que se muestra en la primera pantalla (si `hora` o `lugar` están vacíos, no se muestran).
- El flyer se usa tal cual (VIE 18.DIC, OPEN 16:00); solo se le escribe el nombre. La hora de la portada (`hora`) es independiente.
- `invitados`: la lista de nombres. Quien no esté en la lista puede escribir su propio nombre y también recibe su invitación.
- El flyer base es `assets/invitacion-base.jpg` (720×1280, recuadro verde sin nombre).
- `whatsapp`: tu número con código de país, sin `+` ni espacios (ej. `59171234567`).
- `callmebotApiKey`: opcional, para avisos automáticos (abajo).

## Avisos por WhatsApp

**Opción A (solo poner tu número):** cuando alguien confirma, aparece el botón "Avisarle a Yair" que abre WhatsApp con el mensaje ya escrito ("¡Hola Yair! Soy Fabio y confirmo: voy a la previa"). El invitado solo toca Enviar.

**Opción B (automático, gratis con CallMeBot):** el mensaje te llega solo, sin que el invitado haga nada.
1. Entra a https://www.callmebot.com/blog/free-api-whatsapp-messages/ y sigue los pasos: agregas el número de CallMeBot a tus contactos y le mandas el mensaje que indican.
2. Te responde con tu `apikey`.
3. Ponla en `callmebotApiKey` (y tu número en `whatsapp`).

Nota: la apikey queda visible en el código de la página. Solo sirve para mandarte mensajes a ti mismo, pero si alguien la usa podría spamearte. Para una fiesta entre amigos está bien.

## Publicar en GitHub Pages

1. Crea un repositorio en GitHub (ej. `previa-mamba`), público.
2. Sube todos los archivos de esta carpeta (`index.html`, `assets/`, `fonts/`).
3. En el repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, rama `main`, carpeta `/ (root)` → Save.
4. En 1–2 minutos queda en `https://TU-USUARIO.github.io/previa-mamba/`. Ese es el enlace que mandas.

Para probar en tu compu antes de subir: abre `index.html` con doble clic (los botones de Guardar/Compartir funcionan bien recién en el enlace de GitHub).

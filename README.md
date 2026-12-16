# enkastra-web

Landing page de [enkastra.com](https://enkastra.com). Se sirve desde el VPS con nginx + Traefik (proyecto Docker `enkastra-web`).
Para actualizar: subir cambios a `main` y volver a desplegar el proyecto en Hostinger (el contenedor baja `main` al arrancar).

- `privacidad/` y `privacy/`: política de privacidad en español e inglés. Si cambia lo que el programa envía o lo que se guarda, hay que cambiarla acá y actualizar la fecha.
- `modelos/lobo_liviano.stl`: modelo de ejemplo para bajar (lo usan las notas de certificación de Microsoft Store).
- Los planes de la página (Pro y Taller) son los tipos de licencia del programa.

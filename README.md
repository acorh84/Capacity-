# Planeación de capacidad · Muestra de proyecto

Herramienta web de una sola página (sin servidor ni dependencias) para planear la capacidad de líneas de producción:

- **Modo editor:** tarjetas de Líneas, Números de parte, Demanda, Demanda producción, Matriz de CT y Turnos.
- **Visualizador:** utilización, horas requeridas, mapa de líneas y cuello de botella, y "Mis gráficas".
- **Relaciones:** grafo de tarjetas con líneas animadas y constructor de gráficas.
- Importa y exporta Excel (.xlsx).

> Estado: muestra de proyecto en revisión. Los datos que se ven son de ejemplo.
> Autor: Pedro Loya · © 2026 · Todos los derechos reservados (ver `LICENSE.txt`).

## Uso local
Abre `index.html` en Chrome o Edge. Los datos se guardan en el navegador de cada persona (localStorage).

## Publicar en GitHub Pages
1. Crea un repositorio nuevo y sube estos archivos (`index.html`, `.nojekyll`, `README.md`, `LICENSE.txt`, `AUTORIA.txt`).
2. En **Settings → Pages**, elige *Deploy from a branch*, rama `main`, carpeta `/ (root)`.
3. Tras un minuto, la página queda en `https://<usuario>.github.io/<repositorio>/`.

**Privacidad:** en un repositorio público, la página es pública para quien tenga el enlace. Para restringirla, GitHub Pages desde repositorios privados con acceso limitado requiere un plan de pago (por ejemplo, GitHub Enterprise Cloud). Revisa las condiciones vigentes de tu plan. La página incluye `noindex`, pero eso no la protege de quien tenga el enlace.

## Notas
- No contiene datos reales; no subas aquí información confidencial.
- Para actualizarla, reemplaza `index.html` y haz commit.

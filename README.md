# lakes-web

Sitio de Lakes Soluciones. HTML estático, sin build: se publica tal cual en Cloudflare Workers (assets estáticos, ver `wrangler.jsonc`). Cada push a `main` se publica solo.

- `index.html`: la página. Estilo según el Design.md del brand kit (sección 12, layout editorial).
- WhatsApp: el botón aparece solo al poner el número en la constante `WHATSAPP` al final de `index.html` (formato `569XXXXXXXX`).
- SEO: `robots.txt`, `sitemap.xml`, `og.png` (imagen al compartir), datos JSON-LD en el `<head>`. Las URLs apuntan a `https://lakessoluciones.cl/`.

## Demos (`demos/`)

Cuatro demos de portafolio, cada una es su propio Worker (carpeta con su `wrangler.jsonc`) y se publica en un subdominio: `tienda.`, `onepage.`, `landing.` y `agenda.` de `lakessoluciones.cl`. En Cloudflare, cada Worker se conecta a este mismo repo con **Root directory** `demos/<nombre>`. La web principal las ignora (`.assetsignore`) y las enlaza desde la sección "Demos".

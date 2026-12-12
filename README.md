# Radar Público

Panel abierto de M+ Intelligence en https://radar.mpluscorp.com

Una sola página (`index.html`) sin dependencias. Lee `snapshot.json` del
bucket público `radar-publico` de Supabase Storage, que Apps Script sube
cada hora (repo privado `radar`, `Etapa30_RadarPublico.js`). La página no
lleva claves ni toca la base.

- `?demo` en la URL muestra datos de ejemplo para revisar el diseño.
- `CNAME` le dice a GitHub Pages el dominio. El registro CNAME `radar` →
  `mercedesazurdia.github.io` vive en el DNS de Bluehost.
- Mapa: límites departamentales de Natural Earth (dominio público).

Para cambiar el correo o el WhatsApp: bloque `CONFIG` al inicio del script.

Desde el 26/11/2026 el snapshot (versión 2) trae `hechos` con título, y la
página los muestra en "Qué pasó en <departamento>" y "Los hechos más
cubiertos de la semana". Google Analytics: propiedad `G-947ZEF8PJ4` (la de
mpluscorp.com), con los eventos `clic_<data-mp-medir>`,
`elegir_departamento`, `cambiar_medida` y `abrir_aplica`. Con `?demo` no se
mide nada.

SEO y vista previa al compartir:
- `og-2.jpg` (1200×630): imagen fija de marca para WhatsApp, LinkedIn, X y
  Facebook. No lleva cifras: cambian cada hora. Desde el 11/12/2026 usa las
  letras de M+ y el símbolo como dibujo. `og.jpg` queda con la misma imagen
  para los enlaces viejos.
- `robots.txt` y `sitemap.xml` para buscadores, y `llms.txt` describe el panel
  y sus datos para asistentes de IA.
- Datos estructurados (Organization, WebSite, Dataset) en el `<head>`.

Letras y redacción (11/12/2026):
- Archivo condensada (títulos y cifras) y Archivo (texto), servidas desde
  `fonts/` (licencia OFL en `fonts/OFL-Archivo.txt`). Sin Google Fonts.
- El "M+" de la barra y del ícono es el símbolo de la marca como dibujo,
  no texto.
- Redacción de Guatemala: sin punto medio (se separa con guion), sin punto y
  coma y con fechas completas.

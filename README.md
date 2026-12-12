# Cuervo Pajón — Portafolio web

Sitio de una sola página para Hugo "Cuervo" Pajón, bandoneonista de folclore santiagueño: biografía, galería en vivo, discografía, sección para organizadores, rider técnico y contrataciones.

## Estructura

- `index.html`: todo el sitio (HTML, CSS y JS en un solo archivo, sin dependencias).
- `img/`: fotos del artista, logo (`logo.png`, también favicon) e imagen para compartir (`og.jpg`).
- `video/cuervo-en-vivo.mp4`: video en vivo (comprimido para web) con portada en `img/video-poster.jpg`.
- `presskit-cuervo-pajon.pdf`: press kit descargable de 2 páginas.
- `robots.txt` y `sitemap.xml`: SEO.

## Ver en local

Abrí `index.html` en el navegador, o serví la carpeta:

```bash
npx serve .
```

## Publicar

Desplegado en Vercel (proyecto `cuervo-pajon`), conectado a este repo: cada push a `main` publica una versión nueva.

## Créditos

Fotos: Selena Jara Fotografía y archivo del artista.

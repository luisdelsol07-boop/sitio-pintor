> Este archivo es para **Codex, OpenCode, Claude Code y otras IAs**. Su contenido es el mismo que `CLAUDE.md`; si cambias uno, actualiza el otro igual.

# Sitio Rizzo Ditalia Painting

## Qué hace este proyecto

Sitio web de una sola página, bilingüe (inglés / español), para **Rizzo Ditalia Painting Corporation**, contratista de pintura en Miami, FL. Presenta servicios, galería, datos de contacto, botón de WhatsApp y un formulario de contacto (Web3Forms). Es un sitio estático hecho con [Astro](https://astro.build) (sin base de datos ni backend propio).

| Ruta | Idioma |
| --- | --- |
| `/` | Inglés |
| `/es/` | Español |

## Cómo está organizado

```
src/
  config.ts          Datos de la empresa (SITE), galería (GALLERY), key de Web3Forms
  i18n.ts            Todos los textos en EN y ES (incluye pies de foto)
  layouts/Layout.astro   <head>, SEO, hreflang, Open Graph, JSON-LD
  components/        Header, Hero, Services, WhyUs, Gallery, CallBand, Contact,
                     Footer, WhatsAppButton, Icon; HomePage.astro las une
  pages/
    index.astro      Página en inglés (usa HomePage lang="en")
    es/index.astro   Página en español (usa HomePage lang="es")
    404.astro, robots.txt.ts, sitemap.xml.ts
  styles/global.css  Estilos y variables de color (al inicio del archivo)
  assets/logo.svg    Logo (header, footer y 404)
public/              favicon.svg, og-image.svg, gallery/*.svg (imágenes de muestra)
astro.config.mjs     `site:` = dominio público (canonical, sitemap, Open Graph)
```

Dónde cambiar cada cosa:

- Teléfono, correo, licencia, WhatsApp → `src/config.ts` (`SITE`)
- Textos EN/ES → `src/i18n.ts` (siempre actualizar **ambos** idiomas)
- Fotos de galería → copiar a `public/gallery/` y cambiar `src` en `GALLERY` (`src/config.ts`)
- Colores → variables al inicio de `src/styles/global.css`
- Dominio → `site:` en `astro.config.mjs`

El botón EN | ES guarda la preferencia en `localStorage` (`rdp-lang`); si el navegador está en español y no hay preferencia, redirige a `/es/`.

## Cómo correrlo en Ubuntu

Requisitos: Node.js `>=22.23.4` y npm.

```bash
cd ~/sitio-pintor
npm install
npm run dev        # servidor de desarrollo (http://localhost:4321)
npm run build      # genera dist/
npm run preview    # sirve dist/ localmente
```

Para agentes de IA: levantar el servidor en segundo plano con `astro dev --background` y administrarlo con `astro dev stop`, `astro dev status` y `astro dev logs`.

## Reglas importantes

- **Nunca** escribir contraseñas, llaves de API, tokens ni datos secretos en el código, en `CLAUDE.md`, `AGENTS.md` ni en commits. La access key de Web3Forms vive en `src/config.ts` (`WEB3FORMS_ACCESS_KEY`); aquí solo hay un placeholder (`PASTE_YOUR_WEB3FORMS_ACCESS_KEY_HERE`). No pegar la key real en documentación ni en mensajes de commit. Archivos `.env` están en `.gitignore`.
- Todo texto visible debe existir en inglés y español (`src/i18n.ts`); no escribir textos fijos en los componentes.
- Mantener el sitio estático y sin dependencias nuevas salvo que sea necesario.
- No subir `dist/`, `.astro/` ni `node_modules/` (ya están en `.gitignore`).
- Consultar la documentación de Astro antes de tocar rutas, componentes, estilos o i18n: https://docs.astro.build
- Antes de dar un cambio por terminado, correr `npm run build` y verificar que no falle.
- **Mantener esta documentación al día:** cuando cambie la estructura, los comandos, las reglas o el funcionamiento del proyecto, actualizar `CLAUDE.md` **y también `AGENTS.md`** con exactamente el mismo contenido (solo difiere la nota inicial de `AGENTS.md`).

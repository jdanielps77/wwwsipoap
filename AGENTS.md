# AGENTS.md

Static single-page marketing site for **Sipoap Software** (Spanish-language content). No build system, package manager, tests, or lint. To preview: serve the directory statically, e.g. `python3 -m http.server`. There is no compile/bundle step — edits to `index.html`, `css/style2.css`, `js/`, `img/` take effect on refresh.

## Structure

- `index.html` — the entire site (single page, ~2700 lines). Site copy is Spanish; keep it that way.
- `css/style2.css` — all styling.
- `js/jquery.js`, `js/sipo.js` — both are **empty placeholder files**; don't expect real code here.
- `img/` — local images; some filenames contain spaces (e.g. `img/Presupuestos por APU1_1.png`) — quote paths.
- `robots.txt`, `sitemap.xml` — created for SEO; canonical/host domain is `sipoap.com`.

## Gotchas

- **Generated markup**: `index.html` was produced by the GrapesJS page builder (`gpd-*` classes, random element IDs, inline `<style>`/`<script>` blocks). Inline scripts reference elements by ID: the contact-form submit script targets form `#ibi5c7` and button `#i2anvc`; navbar collapse `#i3vv9`; lightboxes `#iikuo6`/`#i4w0kf`/`#irlwi7`. If you rename/remove an ID, update the matching inline script too.
- **Countup script is a no-op**: it still references `#if37oj`/`#it22qg`/`#ikj6bj`, but those elements were removed with the old "No espere más..." stats section, so it matches nothing and is harmless. Don't restore that section.
- **Section layout (in order)**: `#iftl` (hero, single H1) → `#iva9i` (Nuestros Productos) → `#i2n5f` (Sistemas Online / Presupuestos Online) → `#depreciacion` (Depreciación y Alquiler de Equipos) → `#systempc` (Sistemas para PC: APU V5.0 + APU para Excel) → `#descargas` (FREE downloads: Windows/macOS/Linux + PRO block) → `#imvpx5` (Conozca nuestros sistemas) → `#ixxt9l` (Nuestros clientes) → `#ih8q3w` (Contáctanos) → `#im0u3g` (footer).
- **Navbar**: 4 top-level items (Productos submenu, Clientes, Descargas, Contacto) plus logo `#iffj48` (250×66). "Productos" (`#inb1`) is a hover/click dropdown (`.has-submenu`) whose submenu (`#inb1m`) holds 2 external links opened in new tabs (Presupuestos Online → `https://presupuestos.sipoap.com`, Depreciación y Alquiler Equipos → `https://depreciacion.sipoap.com`) and the internal anchor `#systempc`. Toggle behavior is in the inline `submenu-trigger` script (`.open` class); on mobile (`max-width:768px`) the submenu is static/indented. Don't reintroduce the old pill-style "Presupuestos Online" navbar button.
- **Download links are placeholders**: `#descargas` points to `https://sipoap.com/downloads/apu-v5/APU_V5_Windows.exe` / `APU_V5_macOS.dmg` / `APU_V5_Linux.AppImage` — installers aren't published yet; the user will replace them.
- **Contact form** posts via EmailJS (public key `_idjAl_qPke9Hr95-`, serviceID `default_service`, templateID `template_nbwx5ve`). `action=""`/`data-redirect=""` are intentionally empty. Fields: `name`, `email`, `phone`, `message`.
- **`form.txt` / `form2.txt`** are not content files — they're `lastUpdate` markers for the deploy auto-reload watcher (`window._formUrl = "form.txt"`; a script polls `form2.txt` every 2s and reloads the page on change). Keep them; don't treat them as form submissions.
- **Console error is expected locally**: the poll uses `$.ajax` but the local `js/jquery.js` is empty, so it throws. Harmless in dev; works on the deployed (Cloudflare) site.
- **`index.html.save`** is a stale backup copy of a prior edit (navbar "Presupuestos Online" placement differs). Never edit it as the live file.
- **Palette**: primary `#2563EB`, hover `#1D4ED8`, navy `#0F172A` (navbar/footer/descargas), light accent `#EAF1FF`, footer links `#93C5FD`, FREE badge cyan `#06B6D4`. Old magenta/orange/black shadow colors are gone — don't reintroduce them.
- External anchors that must keep working: `https://presupuestos.sipoap.com` (Presupuestos Online, new tab), `https://depreciacion.sipoap.com` (Depreciación, new tab), mailto `sipoap@protonmail.com`, section anchors (`#iftl`, `#i2n5f`, `#depreciacion`, `#systempc`, `#descargas`, `#ih8q3w`, `#im0u3g`), YouTube lightbox links, and the social footer links.

## Git

- Repo has one commit; the working tree intentionally deletes a legacy template (Bootstrap, `sass/`, `vendor/`, old `js/components/`, etc.). Don't restore those — the site is being reduced to the standalone static files above.

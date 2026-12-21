# smartchargeapp.github.io

Public site of SmartCharge: <https://smartchargeapp.com/>

## Dónde se sirve

Desde el 2026-12-14, Cloudflare Pages, el servicio de Cloudflare que publica un
repositorio de Git como web, sirve los ficheros de este repositorio. El proyecto
de Cloudflare Pages se llama `smartchargeapp-github-io` y está en la cuenta de
Cloudflare de SmartCharge, la misma que tiene la zona DNS de
`smartchargeapp.com`. El proyecto está conectado a la rama `main`, no tiene
comando de compilación y sirve la raíz del repositorio tal cual. Cada push a
`main` despliega la web sin intervención de nadie. El proyecto responde en
`smartchargeapp.com` y también en
<https://smartchargeapp-github-io.pages.dev>, que no pasa por
`smartchargeapp.com`.

Desde el 2026-12-21, `www.smartchargeapp.com` redirige a `smartchargeapp.com`
con un código 301, salvo en las rutas que empiezan por `/.well-known/`, que
responden 200 con `www` y sin `www`. La regla de Cloudflare que hace la
redirección la describe `docs/INFRAESTRUCTURA.md`, sección 1, en
`buca1821/SmartCharge`.

GitHub Pages quedó encendido en este repositorio como vuelta atrás hasta el
2026-12-21. Ese día una tarea programada del dueño borra el fichero `CNAME` con
un PR y apaga GitHub Pages, si antes comprueba que Cloudflare Pages sirve la
web. Mientras `CNAME` siga en el repositorio, GitHub Pages sigue encendido. Cómo
se comprueba y cómo se vuelve a GitHub Pages lo dice `docs/INFRAESTRUCTURA.md`,
sección 1, en `buca1821/SmartCharge`.

## What is served

- `index.html`, `ca/index.html`, `en/index.html`: the page that states what
  SmartCharge is for the user, in Spanish, Catalan and English. The site root is
  the Spanish page; the other two live under `/ca/` and `/en/`. Each one ends
  with the form to sign up to try SmartCharge, which posts to
  `https://alta.smartchargeapp.com/`, a Cloudflare Worker whose code is in
  `buca1821/smartcharge-waitlist`. No form script or service is loaded from a
  third party.
- `privacidad/index.html`, `ca/privacitat/index.html`, `en/privacy/index.html`:
  the privacy policy, in the same three languages. It describes what the form
  collects and what the Worker does with it.
- `terminos/index.html`, `ca/termes/index.html`, `en/terms/index.html`: the
  terms of service, in the same three languages.
- `soporte/index.html`, `ca/suport/index.html`, `en/support/index.html`: the
  support page, in the same three languages.
- `404.html`: the page Cloudflare Pages serves, with status 404, at any address
  this repository does not have. It speaks the three languages at once and is
  noindex. Without it, Cloudflare Pages answers every such address with the home
  page and status 200.
- `robots.txt`, `sitemap.xml`: let every crawler in and list the twelve pages
  above with their versions in the other two languages.
- `favicon.png`, `apple-touch-icon.png`: the app icon.
- `media/`: the short film of the idea page, wide (16:9) and tall (4:5, reframed
  for the phone), in Spanish, Catalan and English (`corto-<lang>.mp4`,
  `corto-<lang>-vertical.mp4`). Only the end card differs between languages.
  The page's player picks the tall one when the screen is taller than wide, and
  fetches the video only on play. Also a 5-second silent preview of the short
  for the header (`corto-avance.mp4`) and the silent loops of the page's images
  (`loop-<name>.mp4`), each with a poster, the same in every language and
  fetched only while they are on screen.
- `og/`: the 1200x630 image a shared link shows, one per language (`es.jpg`,
  `ca.jpg`, `en.jpg`): the short's night, charging, with the page's headline.
  It carries the headline, so a new headline needs a new image.
- `fonts/`: the page's three typefaces (Space Grotesk, IBM Plex Sans and IBM
  Plex Mono), latin subset, and `fonts.css` with their `@font-face` rules. They
  are served from here so that no visitor's browser asks Google Fonts for them,
  which would give Google the visitor's IP address. The fragments in SmartCharge
  keep the Google Fonts link for their previews; `build-site.py` swaps it for
  `/fonts/fonts.css`. SIL Open Font License 1.1, in the two `OFL-*.txt` files.
- `.nojekyll`: hace que GitHub Pages, si alguna vez se vuelve a él, sirva
  `.well-known/` y las páginas generadas tal cual. Cloudflare Pages no lo usa.
- `.well-known/appspecific/com.tesla.3p.public-key.pem`: the public key Tesla
  reads when a car is paired with the app. **Do not move, edit or rename it**:
  Tesla looks for that exact path, and a missing file stops new pairings.

## Where the pages come from

The pages are generated from sources in `buca1821/SmartCharge` by
`scripts/build-site.py` in that repository: the home pages from the idea-page
fragments (`docs/producto/la-idea-de-smartcharge.html` and its `.ca.html` and
`.en.html` versions), and the privacy policy from its Markdown
(`docs/legal/privacidad.md` and its `.ca.md` and `.en.md` translations), and
likewise the terms of service (`terminos*.md`) and the support page
(`soporte*.md`). The generator lives
there and not here, so the code that runs with the deploy key is reviewed in
SmartCharge.

The workflow `.github/workflows/publish-site.yml` in `buca1821/SmartCharge`
regenerates and commits these pages when `main` changes something under
`docs/producto/` or `docs/legal/`. It pushes here with a write deploy key scoped to this
repository; a regeneration that changes nothing does not commit. Search
engines may index the pages since SmartCharge#651, and the generator also writes
`robots.txt` and `sitemap.xml` (SmartCharge#842). Only `404.html` is noindex,
because it has no address of its own.

Do not edit the HTML here: the next publication overwrites it. To regenerate by
hand from a SmartCharge checkout:

    python3 scripts/build-site.py docs/producto /path/to/smartchargeapp.github.io

The two icons are generated once from the app icon and do not change with the
page. The files under `media/` are committed here by hand for the same reason:
`build-site.py` writes only the twelve pages, `404.html`, `robots.txt` and
`sitemap.xml`, so the workflow never touches them.

## Checks after a change

- <https://smartchargeapp.com/> serves the idea page, and its form posts to
  `https://alta.smartchargeapp.com/`.
- <https://smartchargeapp.com/ca/> and `/en/` serve the other two.
- <https://smartchargeapp.com/privacidad/>, `/ca/privacitat/` and `/en/privacy/`
  serve the privacy policy.
- <https://smartchargeapp.com/terminos/>, `/ca/termes/` and `/en/terms/` serve
  the terms of service.
- <https://smartchargeapp.com/soporte/>, `/ca/suport/` and `/en/support/` serve
  the support page.
- <https://smartchargeapp.com/robots.txt> and
  <https://smartchargeapp.com/sitemap.xml> serve with status 200, and the
  sitemap lists the twelve pages.
- An address the site does not have, such as
  <https://smartchargeapp.com/no-existe/>, answers with status 404 and the page
  of `404.html`, not with the home page.
- <https://smartchargeapp.com/.well-known/appspecific/com.tesla.3p.public-key.pem>
  still serves the key with status 200.

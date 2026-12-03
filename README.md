# reichi.com – Relaunch

Personal website of Christian „reichi“ Reichinger, sound engineer and tour manager.
Rebuilt from the previous WordPress site as a self-contained PHP website:
semantic HTML, plain CSS, a few lines of vanilla JavaScript and PHP 8.1+ (tested on 8.3).

No CMS, database, framework, package manager, build step, external fonts, scripts,
analytics or CAPTCHA service. Everything the site needs is in this repository.

The same code also serves two department websites, each in its own subfolder that the
hosting panel maps to its own domain: **reichi.it**, event IT (`htdocs/it/`, see
[reichi.it (IT department)](#reichiit-it-department)) and **rstream.at**, live-stream
production (`htdocs/rstream/`, see [rstream.at (streaming department)](#rstreamat-streaming-department)).

- `MIGRATION.md` – what was migrated from the old site, what changed, what is still open
- `ASSETS.md` – image manifest (source URL, local file, use, credit, concerns)

## Design direction (short)

Dark, atmospheric base with a fine film grain over the whole page (`body::after`, tile
`assets/images/grain.png` from `tools/build-grain.py`; delete that rule to go back to flat
colour). With JavaScript and without reduced motion the static tile is replaced by a film
strip (`grain-frames.png`, section 9 of `main.js`): eight uncorrelated frames stepped at
about 12 fps, so the grain flickers like real film instead of sitting still. Reduced motion
and no-JS keep the static tile. Delete section 9 to stop the flicker. Type is a warm off-white,
with one restrained accent inspired by stage
lighting (`#ff4d3a`). Large system-font typography (`system-ui` stack for
copy, a monospace stack for labels, numbers and captions – a nod to patch lists and
stage plots). The existing photographs carry the composition: the hooded black-and-white
portrait opens the page, the red-lit stage photo sits full-bleed behind the biography,
the Prague/Max the Sax series forms the gallery, the studio portrait anchors the
booking section. References are set as typographic line-ups, not cards.

Motion is limited to opacity/transform (plus the hero canvas and the film-grain frames) and runs only under
`prefers-reduced-motion: no-preference`: a staggered hero entrance and section reveals on
scroll, and – on devices with a real mouse only – two pointer reactions in the hero
(section 7 of `main.js`): the red stage glow (`.hero__spot`) pans slowly toward the pointer
like a follow spot while portrait and text shift a few pixels against each other, and the
thin stage-edge line beside the portrait becomes an oscilloscope trace (`.hero__scope`)
that ripples when the pointer moves near it and settles back to a straight line. Touch
devices, reduced motion and no-JS all get the unchanged static hero (CSS line, breathing
glow). Both effects stop computing as soon as they have settled or the hero leaves the
viewport. To drop them, delete section 7 of `main.js` (the `.hero__spot` element must stay –
it is the stage glow itself; the `.hero__scope` canvas can go).

## Structure

```
htdocs/                  <- the web root: upload the CONTENTS of this folder via FTP
  index.php              home page (all sections, legacy anchors preserved)
  contact.php            POST handler (Post/Redirect/Get)
  impressum/index.php    legal notice (existing path kept)
  datenschutz/index.php  privacy statement (new)
  404.php                error page (wired via ErrorDocument in .htaccess)
  .htaccess              Apache rules: blocks app/ + storage/, caching, old WP redirects
  assets/css/style.css   the stylesheet (design tokens at the top)
  assets/js/main.js      nav toggle, header state, reveal, lightbox
  assets/images/         photos (jpg + webp, several widths), logos, icons
  robots.txt, sitemap.xml, site.webmanifest, favicon.ico
  it/                    web root of reichi.it – see "reichi.it (IT department)" below
    index.php, contact.php, 404.php, impressum/, datenschutz/   same pattern, SITE = 'it'
    .htaccess            404 rewrite that works as own domain and as /it/ subfolder
    assets/css/it.css    light theme + reichi.it components (loaded after style.css)
    assets/js/it.js      the animated network plan over the festival ground in the hero
    assets/css/style.css, assets/js/main.js,
    assets/images/{grain,grain-frames}.png,
    assets/images/logos/{bleedingstar,rstream-paper}.png
                         COPIES of the shared files (tools/sync-site-assets.sh)
    assets/images/festival-ground-{960,640}.webp   the isometric festival ground (hero)
    assets/images/icons/, favicon.ico, share-reichi-it.png, robots.txt, sitemap.xml
  rstream/               web root of rstream.at – see "rstream.at (streaming department)" below
    index.php, contact.php, 404.php, impressum/, datenschutz/   same pattern, SITE = 'rstream'
    .htaccess            404 rewrite that works as own domain and as /rstream/ subfolder
    assets/css/rstream.css   dark broadcast theme + multiviewer hero (loaded after style.css)
    assets/js/rstream.js the live vision-mixer in the hero (timecode, cuts, tally, meters, log)
    assets/css/style.css, assets/js/main.js,
    assets/images/{grain,grain-frames}.png,
    assets/images/logos/{bleedingstar,reichi-it}.png
                         COPIES of the shared files (tools/sync-site-assets.sh)
    assets/images/rstream-{mark,wordmark}.svg      hexagon (sharp vector) and „STREAM“ (traced from the original logo)
    assets/images/icons/, favicon.ico, share-rstream.png, robots.txt, sitemap.xml
  app/                   PHP code – not reachable from the browser (.htaccess + PHP guard)
    bootstrap.php        shared entry (config, helpers, content, security headers)
    config.example.php   template for config.php
    config.php           your configuration (in the ZIP; not versioned in git)
    content.php          ALL editable copy, references, links, photo + logo metadata
    content-it.php       the same for reichi.it
    content-rstream.php  the same for rstream.at
    contact.php          form validation, rate limiting, mail()
    contact-handler.php  the POST flow shared by htdocs/contact.php, it/contact.php and rstream/contact.php
    helpers.php          escaping, <picture> rendering, CSRF, session, icons
    templates/           header.php, footer.php, sections/ (reichi.com + the building blocks
                         shared by the department sites: services, process, why, inquiry,
                         projects), it/ (reichi.it hero + reference), rstream/ (rstream.at
                         hero + use cases), partials/contact-form.php, legal/ (Impressum, Datenschutz)
  storage/               writable runtime data – not reachable from the browser
    ratelimit/           one small JSON file per sender hash (auto-pruned)
    logs/mail.log        mail failures (timestamp + error only)
    secret.php           auto-generated secret for hashing IPs (created on first visit)
assets-src/originals/    untouched originals downloaded from the old site (do not upload)
assets-src/brand/        reichi.it and rstream.at logo files (SVG + PNG, light and dark) – do not upload
tools/build-images.py    optional dev helper to regenerate image derivatives
tools/mark.py            the hexagon „R“ as path data (normalised from assets-src/originals/reichi-mark.svg), used by the brand scripts
tools/build-mark.py      optional dev helper: reichi.com favicons, touch icons and safari-pinned-tab.svg from the mark
tools/build-it-brand.py  optional dev helper: reichi.it logo, favicons, share image
tools/build-it-ground.py optional dev helper: keys and crops the festival-ground picture for the reichi.it hero
tools/build-rstream-brand.py  optional dev helper: traces „STREAM“ from the R-Stream logo, adds the hexagon, favicons, share image
tools/sync-site-assets.sh  copies style.css / main.js / grain.png / grain-frames.png / logos into htdocs/it/ and htdocs/rstream/
tools/build-zip.sh       optional dev helper to build the upload ZIP
tools/deploy-ftp.py      optional dev helper: list / diff / upload htdocs/ via FTPS (never deletes)
```

## Requirements

- Any ordinary shared web host with **PHP 8.1 or newer** (developed and tested with
  PHP 8.3). Needed extensions: `mbstring`, `filter`, `ctype`, `session`, `json` – all part
  of standard hosting builds. `gd` is **not** required; images are pre-generated.
  If the host lets you pick a PHP version in its control panel, pick 8.3 (or 8.2/8.1).
- Apache with `.htaccess` support (the default on shared hosting). Nothing else has
  to be configured on the server: no vhost, no nginx, no shell access.
- **The host's PHP `mail()` function must be allowed** for the contact form. On shared
  hosting this is normally the case. If not, the form says so honestly and shows the
  direct e-mail and phone links – nothing breaks silently. The site deliberately has no
  SMTP client.
- HTTPS (Let's Encrypt via the hosting panel). The canonical address is
  `https://www.reichi.com`.
- PHP must be able to write into `storage/` (see step 5 below).

## Installation via FTP (shared hosting)

1. Unzip `reichi-website-<date>.zip` on your computer.
2. Open `htdocs/app/config.php` in a text editor and check the values – at minimum
   `mail_to` (where inquiries go) and `mail_from` (an address **on your own domain**, e.g.
   `website@reichi.com`; create it as a mailbox or alias in the hosting panel so the
   host accepts it as sender). Save as UTF-8.
3. Connect with your FTP program (FileZilla, Cyberduck, WinSCP …) and open the web
   root of the domain – usually called `public_html`, `htdocs`, `httpdocs`, `www` or
   `web`. Delete or move away the old WordPress files.
4. Upload **everything inside** `htdocs/` – the files (`index.php`, `.htaccess`, …) and
   the folders (`assets/`, `app/`, `storage/`, `impressum/`, `datenschutz/`). Not the
   `htdocs` folder itself, and not `assets-src/`, `README.md` etc.
   Make sure hidden files (`.htaccess`) are shown and transferred (FileZilla:
   *Server → Force showing hidden files*).
5. Permissions: PHP has to write into `storage/`, `storage/ratelimit/` and
   `storage/logs/`. On most hosts (PHP runs as your FTP user) this already works with
   the default `755`. If the form later reports a rate-limit/storage problem or
   `storage/secret.php` is never created, set those three folders to `775` (or as a
   last resort `777`) in the FTP client (right click → *File permissions*).
6. Open `https://www.reichi.com/`. On the first visit the site creates
   `storage/secret.php`. Then test:
   - `https://www.reichi.com/app/content.php` and `/storage/secret.php` must show an
     empty page or *404 / 403* – never text or code.
   - Send yourself a test inquiry via the form and check that it arrives (also look
     in spam; see *Mail* below).
7. Set up a redirect from `http://` to `https://` and from the alias domains. Most
   hosting panels have a switch for this ("force HTTPS" / domain forwarding). If yours
   does not, remove the `#` in front of the `mod_rewrite` block in `.htaccess`.

The whole site lives in the web root, so **no access to Apache/nginx configuration is
required**. `app/` and `storage/` are protected twice: by their own `.htaccess`
(`Require all denied`, plus a `RedirectMatch 404` rule in the root `.htaccess`) and, in
case `.htaccess` were ignored, by a PHP guard at the top of every file in `app/` that
answers 404 to direct requests. `storage/secret.php` is a PHP file returning a string,
so a direct request produces an empty page instead of the value.

### Testing in a subfolder next to the old site

You can upload the contents of `htdocs/` into a subfolder (e.g. `public_html/neu/`)
while the old WordPress site keeps running in the root. The site detects the prefix
automatically (`base_path()` in `app/helpers.php`, derived from the request path) and
builds every internal link, asset URL, form action and redirect with it – so
`https://www.reichi.com/neu/` works, including the contact form and legal pages.

Two things are different in a subfolder, both on purpose:

- every page carries `<meta name="robots" content="noindex">`, so the test copy never
  competes with the live site in search engines;
- `robots.txt` and `sitemap.xml` are static files meant for the domain root and are
  simply not used there.

Old WordPress installs catch unknown URLs with their own `index.php`; that is why an
unpatched copy showed WordPress errors inside `style.css` – the browser asked for
`/assets/css/style.css` in the root. With the automatic prefix this no longer happens.
If detection should ever fail on an unusual server, set `'base_path' => '/neu'` in
`app/config.php`.

When going live, delete the WordPress files from the root and move the contents of
the subfolder up (or upload again into the root). Remove `base_path` from `config.php`
if you had set it.

### Optional hardening: files above the web root

If your host lets you upload one level above the web root (many do), move `app/` and
`storage/` there so they are outside the document root entirely:

```
/                      (your FTP home)
  app/
  storage/
  public_html/         (everything else from htdocs/)
```

The entry files look for `app/` inside the web root first and one level above second,
and `storage_dir` in `config.php` defaults to the folder next to `app/`. Nothing has to
be edited.

### Own server (VPS, Plesk, nginx …)

Point the document root at `htdocs/`. For nginx replicate what the `.htaccess` does:
`location ~ ^/(app|storage)(/|$) { return 404; }`, `error_page 404 /404.php;`, the
old-WordPress-path redirects listed in `MIGRATION.md`, and the canonical redirect to
`https://www.` (see [Redirects](#redirects)).

### Redirects

- Canonical host for every site is `https://www.` (301). Apex and plain `http://` are
  redirected there by `.htaccess`: `reichi.com` → `https://www.reichi.com`,
  `reichi.it` → `https://www.reichi.it`, `rstream.at` → `https://www.rstream.at`.
  Alias domains on the reichi.com vhost (`reichi.at`, `christianreichinger.at`,
  `christianreichinger.com`) follow the same rule to `https://www.reichi.com`.
  The department rules match only their own hostname, so `www.reichi.com/it/` is not
  rewritten to `www.reichi.it/it/`. A request for that folder over `http://` is
  upgraded to `https://` on the same host. With `enforce_host` set, PHP then redirects
  to the department's canonical URL.
- Old WordPress paths (`/wp-content/…`, `/feed/`, `/xmlrpc.php`) → `/` (301): already in
  `.htaccess`.
- HSTS: enable `Strict-Transport-Security` (commented in `.htaccess`) only after HTTPS
  works reliably.

### Mail

PHP's `mail()` hands the message to whatever the host configured (usually a local
sendmail/Postfix). For reliable delivery to the inbox:

- `mail_from` must be an address on the site's domain; create it in the hosting panel.
- Check the host's SPF record includes their mail servers (usually done for you).
- If the host forbids the `-f` envelope parameter (the log then shows a sendmail
  error), set `'mail_envelope_from' => null` in `config.php`.
- If `mail()` is disabled altogether, set `'mail_enabled' => false`; the form then shows
  the failure message with direct contacts instead of pretending.

## Search Console (SEO-08 – owner action, no code change)

The site itself is ready for indexing (canonicals, `robots.txt`, `sitemap.xml`, 404 pages,
structured data). What only the owner can do:

1. Open [Google Search Console](https://search.google.com/search-console) and add a
   **Domain property** `reichi.com` (covers http/https, www/non-www and the alias domains
   are separate). Verify via the DNS TXT record Google shows you – enter it at the domain
   provider / hosting panel under DNS. No file or meta tag on the website is needed.
2. *Sitemaps* → submit `https://www.reichi.com/sitemap.xml`.
3. *URL inspection* → check `https://www.reichi.com/` and request indexing once.
4. After a few weeks, look at: *Performance* (which queries bring impressions – brand
   vs. service terms, click-through rate of the home page), *Pages* (old WordPress URLs
   should show as redirected, nothing "Not found" that matters), *Core Web Vitals* (real
   user data, which no lab test replaces), *Mobile usability*.
5. Optional: Bing Webmaster Tools can import the verified Search Console property.

Never paste verification codes or account credentials into chats or the repository.

## Configuration (`app/config.php`)

| key | meaning |
|---|---|
| `base_url` | canonical origin, used for `<link rel=canonical>`, Open Graph, structured data |
| `mail_to` | recipient of inquiries (default `reichi@reichi.com`) |
| `mail_from`, `mail_from_name` | sender; **must be an address on the site's domain** so SPF/DMARC pass. The visitor's address is only used in `Reply-To`. |
| `mail_envelope_from` | passed as `-f` to sendmail; set to `null` if the hoster forbids it |
| `mail_enabled` | `true` by default. `false` → the form reports „could not send“ and shows direct contacts (use locally or while the host has no mail) |
| `secret` | random string (≥ 32 chars) used to hash IP addresses for rate limiting. Leave empty to have it generated automatically into `storage/secret.php` on the first visit |
| `rate_limit` | `max_per_window` (5) per `window_seconds` (3600), `min_interval` (20 s), `retention_seconds` (86400) |
| `storage_dir` | writable directory; default `storage/` next to `app/` (blocked by `.htaccess`) |
| `hero_visual` | `'photo'` (default) shows the portrait photograph; `'animation'` shows the cursor-following head in the same box – see [Hero head animation](#hero-head-animation) |
| `base_path` | `null` = detect automatically. Set e.g. `'/neu'` only if the site runs in a subfolder and detection fails |
| `log_mail_failures` | write `storage/logs/mail.log` (timestamp + error only, never form content) |
| `force_secure_cookie` | set `true` when served exclusively over HTTPS behind a proxy that hides `HTTPS` |
| `spam` | built-in content filter, see [Spam protection](#spam-protection): `min_seconds` (5), `max_links` (1, only with JavaScript; 0 without), `reject_scripts` (Unicode scripts that mark a message as spam when they make up more than 40 % of the letters), `blocked_terms` (case-insensitive substrings), `log` (write `storage/logs/spam.log`) |
| `turnstile` | optional Cloudflare Turnstile: `site_key`, `secret_key` (both empty = off), `appearance` (`'always'` or `'interaction-only'`) |
| `site_name` | short name used in the inquiry mail text („Neue Anfrage über reichi.com“) |
| `sites` | per-site overrides: `sites.it` for reichi.it and `sites.rstream` for rstream.at – see [reichi.it](#reichiit-it-department) and [rstream.at](#rstreamat-streaming-department). Any key above can be overridden there; in addition `own_domain` (public URLs without the local subfolder) and `enforce_host` (301 to the own domain) |

`app/config.php` is git-ignored in this repository; the upload ZIP ships it as a copy
of `config.example.php`. If it is missing the site falls back to the example values.

## reichi.it (IT department)

`htdocs/it/` is a second, independent website – **reichi.it**, event IT (network, Wi-Fi,
internet uplink, on-site operation, consulting) – that shares the PHP code in `app/` with
reichi.com but has its own copy (`app/content-it.php`), its own light theme (`it/assets/css/it.css`),
its own logo, favicons, robots/sitemap and mail settings. The public PHP files in `it/`
define `SITE = 'it'`; `bootstrap.php` then loads `content-it.php` and applies the
overrides from `config.php` → `'sites' => ['it' => […]]`.

### Hosting panel: map the domain to the folder

1. Upload everything as usual (step 4 above) – `it/` comes along inside `htdocs/`.
2. In the hosting panel add the domain **reichi.it** (and `www.reichi.it` as alias) to the
   same account and set its **document root / base folder to the `it/` subfolder** of the
   reichi.com web root (e.g. `public_html/it`). Enable HTTPS (Let's Encrypt) for it.
3. Create the mailboxes or aliases **`reichi@reichi.it`** (recipient) and
   **`website@reichi.it`** (sender) so the host accepts the sender address (SPF/DMARC).
   Both names are preset in `config.php` under `sites.it`.
4. Open `https://www.reichi.it/` and check: page, Impressum, Datenschutz, a test inquiry.
   `http://` and `https://reichi.it/` redirect there (301) via `it/.htaccess`.
5. When that works, set `sites.it.enforce_host` to `'www.reichi.it'` in `config.php`. From then
   on `https://www.reichi.com/it/…` answers with a permanent redirect to `https://www.reichi.it/…`.
   Until then the folder stays reachable as `www.reichi.com/it/` – automatically with
   `noindex`, because the code detects that it is running in a subfolder.
6. Optional: a second Turnstile widget for the domain reichi.it (or add reichi.it to the
   existing widget) and enter its keys under `sites.it.turnstile`.
7. Optional: Search Console property for `https://www.reichi.it/`, sitemap `https://www.reichi.it/sitemap.xml`.

Why copies of `style.css`, `main.js`, `grain.png` and `grain-frames.png` inside `it/assets/`: once the domain
points at `it/`, the browser cannot load anything from the parent folder. PHP can (`../app/`),
static files cannot. After changing one of the shared files run `sh tools/sync-site-assets.sh`
(it refreshes the copies for reichi.it and rstream.at alike); `tools/build-zip.sh` refuses to
package when the copies are stale.

The building blocks that both department sites share – Leistungen (`sections/services.php`),
Ablauf (`sections/process.php`), Warum ich (`sections/why.php`), the card grid used for
references and use cases, and Anfrage & Kontakt (`sections/inquiry.php`) – live in
`app/templates/sections/` with their CSS in section 9b of `style.css`. They are coloured
entirely through the design tokens, so `it.css` and `rstream.css` only redefine `:root`
and a handful of overrides.

### What differs by design

- Light „paper“ background with the same film grain, an electric blue-green accent
  (`--accent` in `it.css`, used for fills, lines and glows only; text uses the darker
  `--accent-ink`), reichi.com's red only on the primary button. The wordmark sets „reichi“ in ink
  and „.it“ knocked out of a rounded accent tag (`brand_wordmark` in `content-it.php`, an
  SVG image in header and footer; the bolt lives in favicon and badge); the second
  headline line carries a soft glow that flickers briefly every few seconds
  (motion only without `prefers-reduced-motion`). Du-form, lighter tone, a few English lines
  (`lang="en"`).
- Hero: an isometric model of a festival ground (generated picture, backdrop keyed out by
  `tools/build-it-ground.py`, see ASSETS.md) with the network plan laid over it as inline SVG
  (`app/templates/it/hero.php`: node coordinates in the picture's 1000×1000 box, fibre runs,
  a dashed reserve link). `it.js` adds two canvases: a breathing Wi-Fi coverage field under the
  access points, travelling packets, a simulated link failure every few seconds (red marker,
  traffic reroutes over the reserve link, status line and terminal strip report it) and – mouse
  only – the pointer as a client device that associates with the nearest AP. A third canvas
  (`.it-spark`) lies over the text block only: small sparks jump off the letters of the glowing
  headline line, now and then a current crawls along its baseline, and every 11–16 s a power
  surge makes headline and tagline flicker while strikes run along the whole line – the picture
  on the right is never touched. Positions come from the text's line boxes, so it follows any
  wrap. Nothing moves with `prefers-reduced-motion`; without JavaScript the picture, the static
  plan and the first three terminal lines remain.
- Form: same partial and same protection; the subject is a select (Aufbau, Betrieb vor
  Ort, Beratung, Sonstiges). Inquiries go to `reichi@reichi.it`, redirect anchor `#anfrage`.
- „Verbundene Projekte“ reuses `sections/projects.php` with its own list in `content-it.php`
  (reichi.com, BleedingStar, rstream.at). The reichi.com card is a text wordmark with the
  hexagon mark (`'logo' => ['brand' => …]`), the two logo files are copies kept in sync by
  `tools/sync-site-assets.sh`; both are light and inverted for the light page.
- Impressum and Datenschutz use the shared templates in `app/templates/legal/` with the
  same owner data; reichi.it adds one sentence (same media owner as reichi.com) and has
  no image credits.
- Logo: `assets-src/brand/reichi-it-logo.svg|png` (for light surfaces),
  `reichi-it-logo-dark.svg|png` (for dark surfaces), `reichi-it-mark.svg` (badge). The script
  also writes the favicons, the share image and the card logo for reichi.com. Regenerate with
  `python3 tools/build-it-brand.py` (needs `fonttools`, `cairosvg`, `pillow`, `skia-pathops` and
  Inter Bold).

## rstream.at (streaming department)

`htdocs/rstream/` is the third website – **rstream.at**, live-stream production (multi-camera,
vision mixing, encoding and delivery, recording) – built exactly like reichi.it: the public PHP
files define `SITE = 'rstream'`, `bootstrap.php` loads `app/content-rstream.php` and the
overrides from `config.php` → `'sites' => ['rstream' => […]]`; the page renders the shared
building blocks (`sections/services`, `process`, `why`, `projects`, `inquiry`) around its own
hero (`app/templates/rstream/hero.php`) and a use-case grid (`rstream/usecases.php`).

### Hosting panel: map the domain to the folder

Same steps as for reichi.it, with these names:

1. Domain **rstream.at** (alias `www.rstream.at`; `base_url` is `https://www.rstream.at`) →
   document root **`rstream/`** inside the reichi.com web root (e.g. `public_html/rstream`),
   HTTPS enabled.
2. Mailboxes or aliases **`office@rstream.at`** (recipient) and **`website@rstream.at`**
   (sender), preset in `config.php` under `sites.rstream`.
3. Check `https://www.rstream.at/` (page, Impressum, Datenschutz, test inquiry).
   `http://` and `https://rstream.at/` redirect there (301) via `rstream/.htaccess`. Then set
   `sites.rstream.enforce_host` to `'www.rstream.at'`. Until then the folder is reachable as
   `www.reichi.com/rstream/` with `noindex`.
4. Optional: Turnstile widget for rstream.at (`sites.rstream.turnstile`), Search Console
   property and sitemap `https://www.rstream.at/sitemap.xml`.

### What differs by design

- Dark „control room“ base like reichi.com but with a cooler black (`#0b0b10`) and a broadcast
  violet as accent (`--accent` in `rstream.css` for fills, lines, glows and the primary button
  with dark type on it; text uses the lighter `--accent-ink`). Tally red (`--live`) is reserved
  for the on-air indicators, tally green (`--pvw`) for the preview. The header shows the hexagon
  mark (`logo_mark()`, in the original logo it is the „R“ of R-STREAM) and „STREAM“ as an SVG
  wordmark traced from the original logo (`brand_wordmark` in `content-rstream.php`).
- Hero: a stylised multiviewer of a live-stream control room (`rstream/hero.php`): header bar
  with blinking LIVE badge, timecode and encoder status, a large programme picture with a stereo
  level meter beside it, four camera tiles with tally (red = programme, green = preview) and a
  terminal strip. The „pictures“ are CSS gradient scenes (wide shot, vocals, drums, crowd), no
  photographs. `rstream.js` runs the show: the timecode follows the clock at 25 fps, every 4–8 s
  the preview is cut (occasionally mixed) into the programme and a new preview is chosen, the
  meters breathe with a 4/4 pulse and a peak-hold line, the terminal types the status lines from
  `content-rstream.php` and logs each cut; with a mouse, the tile under the pointer becomes the
  preview and is taken on the next cut. Levels are written as CSS custom properties
  (`--level`, `--peak`) – no inline styles, CSP stays strict. Nothing moves with
  `prefers-reduced-motion`; without JavaScript the panel shows Cam 1 on air, Cam 2 in preview
  and the first three terminal lines.
- Sections: Leistungen (Produzieren, Übertragen, Festhalten), Ablauf (Briefing, Konzept &
  Technik, Probe & Sendung, Aufzeichnung & Übergabe), Warum ich, **Einsatzbereiche** (use-case
  cards – there are no confirmed streaming references yet, see MIGRATION.md; the last card
  links to the stage references on reichi.com), Verbundene Projekte (reichi.com, reichi.it,
  BleedingStar – light logos, nothing inverted), Anfrage (subject select: Livestream,
  Aufzeichnung, Hybrid-Event, Sonstiges; inquiries go to `office@rstream.at`).
- Logo: `assets-src/brand/rstream-logo.svg|png` (dark ink, for light surfaces) and
  `rstream-logo-dark.svg|png` (light ink, for dark surfaces): „STREAM“ traced from the original
  `assets-src/originals/rstream.png`, the hexagon „R“ from `tools/mark.py`, by
  `tools/build-rstream-brand.py`, which also writes the
  header mark and wordmark, favicons, touch icons, the share image and the card logos
  `htdocs/assets/images/logos/rstream.png` (reichi.com) and `rstream-paper.png` (reichi.it) –
  hexagon in rstream.at's violet as the only accent, „STREAM“ in each site's ink. Regenerate with
  `python3 tools/build-rstream-brand.py` (needs `potracer`, `cairosvg`, `pillow`, `numpy`,
  `fonttools` and Inter Bold).

## Editing content

Everything editable lives in **`app/content.php`**, one PHP array with comments:

- **Texts**: `hero`, `skills`, `about`, `hire`, `projects` – plain strings, escaped on output
  (do not put HTML in them).
- **References**: `portfolio.groups[*].items` – three separate lists (FOH mixed for /
  worked together with / festivals & venues). Add or remove names; counts update
  automatically. They are rendered as set lists on paper taped to the wall with gaffer
  tape (`sections/portfolio.php`, CSS block 5.4 – pure CSS, no images, the names stay
  plain text in numbered lists). Optional per group: `set_label` (small line top left),
  `count_label` (word after the count), `footer` (line under the list).
- **Client logos**: `clients.items` – name, URL (or `null`), file in `assets/images/logos/`,
  intrinsic width/height, alt text, `light_bg => true` for logos that ship with a white
  background (they are placed on a light plate).
- **Contact details**: `contact` – address, e-mail, phone (`phone_display` for humans,
  `phone_href` for the `tel:` link), UID, alias domains.
- **Navigation**: `nav` and `nav_cta`.
- **Photos**: `photos` – see below.
- **Legal texts**: directly in `impressum/index.php` and `datenschutz/index.php`
  (they are prose, not data). Marked `[BESTÄTIGEN]` passages need owner/hoster input.

### Replacing or adding a photograph

1. Put the original into `assets-src/originals/`.
2. Add an entry to `PHOTOS` in `tools/build-images.py` (name, source file, widths; optional
   portrait crop) and run `python3 tools/build-images.py` (needs Python 3 + Pillow –
   development machine only, never on the server). It writes `name-<width>.jpg` and `.webp`
   into `htdocs/assets/images/photos/` without ever upscaling.
3. Add the photo to `photos` in `content.php` with `file`, `widths`, `width`/`height` of the
   largest variant, `alt`, `caption`, `credit`, and optionally `portrait` for the mobile crop.
4. Reference it from `hero.photo`, `about.photo`, `hire.photo` or `gallery.items`.

Without Python you can also export the sizes from any image editor as long as the file
names follow the `name-<width>.jpg` / `.webp` pattern listed in `widths`.

### Hero head animation

`'hero_visual' => 'animation'` in `app/config.php` replaces the hero photograph with a
portrait whose head turns to follow the mouse pointer. It occupies exactly the box the
photo uses (same classes, same aspect ratios, same entrance animation); nothing else on the
page moves.

How it works (`tools/build-character-frames.py`, section 8 of `main.js`):

- Source of the frames in the repo is `assets-src/originals/character-head-turn-20261015.m4v`
  (1280×720, 24 fps, 21.2 s): the head turns once counter-clockwise through the eight
  compass directions under a blue spotlight and returns to the camera. The earlier clockwise
  clip `character-head-turn.mp4` is still in the repo; pass its path to rebuild that version.
  The script reads the video with OpenCV, measures the background colour from the darker half
  of the frame border (so a spotlight does not tint it), locates the face by skin colour and,
  when the light leaves no skin colour, with YuNet (`tools/face_detection_yunet_2023mar.onnx`),
  tracks facial features and derives a gaze angle per frame. It then picks **64 frames** at
  5.625° steps (index 0 = up, clockwise) – choosing frames so that the excursion changes
  smoothly around the circle – and writes them as 720×720 WebP crops to
  `assets/images/character/frame-00…63.webp`, plus `center.webp` (video frame 0, looking into
  the camera) and `manifest.json` (frame count, background `#291586`, face at 0.50 / 0.45).
  The video is **never** played or seeked in the browser.
- The template renders one `<picture>`: its first `<source>` serves `center.webp` only on
  devices with a real mouse (`(hover: hover) and (pointer: fine)`); phones and tablets fall
  through to the original photograph exactly as in photo mode (one download either way,
  preload carries the same media condition). An empty `<canvas>` sits on top. After the
  `load` event, on mouse devices without `prefers-reduced-motion`, the 64 frames (~1.6 MB)
  are fetched and decoded; then the canvas takes over. The current set is about 570 KB.
- Each animation frame computes the pointer angle to the face (`atan2`), smooths it with a
  shortest-path angular lerp (factor 0.26 → ~35 ms per step), maps it to the nearest of the
  64 frames and draws **exactly one** frame at full opacity with cover fitting – no
  blending, so no ghosting. Within 12 % of the shorter viewport side around the face the
  centre frame is shown (eye contact). The loop stops as soon as the pose has settled and
  while the hero is off screen or the tab hidden.
- Touch devices, and every device when `'hero_visual'` is `'photo'`, see the black-and-white
  hood portrait (`portrait-hood`, source `assets-src/originals/portrait-hood-bw.jpg`).
  Mouse users with reduced motion or without JS see the static `center.webp`; if any frame
  fails to load the still stays.
- Texts live in `content.php` under `hero.animation`. The `alt` must be true for both the
  photo and the still. `hero.animation.credit` is `null` until the owner confirms the source
  of the video, so mouse devices show no „Foto:“ line. Touch devices and photo mode show
  the still’s credit, Lothar Prokop – lotharprokop.com. The photo URLs carry `?v=` (mtime of
  the largest WebP) because jpg/webp responses are cached immutable for a year.

Regenerate frames (development machine only): `pip install opencv-python-headless numpy`,
then `python3 tools/build-character-frames.py`. The script prints the frame numbers it
identified for the eight directions and the chosen 64.

### Design tokens

Colours, type scale, spacing and the header height are CSS custom properties at the
top of `assets/css/style.css` (`:root`). Fonts are system stacks only.

## Contact form behaviour

- Fields: name*, e-mail*, phone (optional), subject, message*. Server-side validation with
  length limits, e-mail syntax check, control-character stripping; field-level error
  messages with `aria-describedby`/`aria-invalid`; inputs are preserved after errors.
- Post/Redirect/Get: `contact.php` always answers with `303 → /#hire`; status, errors and
  values travel once through the session (flash). Reloading never re-submits.
- Protection: CSRF token (session), two invisible honeypot fields, time trap, content
  filter, per-sender rate limit stored as `storage/ratelimit/<hmac(ip)>.json` with
  `flock()`, automatic pruning after `retention_seconds`, optional Cloudflare Turnstile.
  Details in [Spam protection](#spam-protection). No IP addresses are stored in clear text.
- Mail: `mail()` with fixed `From`, `Reply-To` only from the validated visitor address,
  UTF-8 subject encoding, all header values stripped of CR/LF. If `mail()` returns `false`
  the visitor sees an explicit failure message with e-mail/phone alternatives; a line is
  written to `storage/logs/mail.log`. A „sent“ message means the transport **accepted**
  the mail, not that it was delivered – the UI wording says so.
- Cookie: one session cookie `reichi_session` (HttpOnly, SameSite=Lax, Secure on HTTPS),
  set on the home page and the form handler only. No other cookies.

## Spam protection

The handler `contact.php` runs these checks in order. Everything up to and including the
rate limit works without any external service or account.

1. **Honeypots** – two hidden fields (`website`, `email_confirm`) that humans never see.
   Filled → the bot gets a fake „sent“ page, nothing is mailed.
2. **Time trap** – the session remembers when the form was rendered; submissions faster
   than `spam.min_seconds` (default 5 s) are treated like honeypot hits.
3. **Validation + CSRF** as before.
4. **Content filter** (`contact_spam_check()` in `app/contact.php`) – rejects a message
   with the visible status „Die Nachricht wurde als Werbung eingestuft“ and keeps the
   entered values, so a wrongly caught human can rephrase. Reasons:
   - `markup` – HTML anchors, `<script>`, BBCode `[url]`/`[link]`;
   - `links` – more than `spam.max_links` URLs in subject + message. Browsers with
     JavaScript send a `js_token` (derived from the CSRF token); without it the
     allowance is **0** links, because almost all form bots do not run JavaScript;
   - `name` – name contains a URL or no letter at all;
   - `term` – one of `spam.blocked_terms` occurs (case-insensitive substring, so keep the
     list short and specific; „seo“ also matches „Seoul“);
   - `script` – at least 10 letters and more than 40 % of them in one of
     `spam.reject_scripts` (default Cyrillic, Han, Hangul, Hiragana, Katakana, Thai).
     Remove a script from the list if you expect real inquiries in that language.
5. **Rate limit** as described above.
6. **Cloudflare Turnstile** (only when configured, see below).

Every rejection is appended to `storage/logs/spam.log` as
`[date] reason <12-char hash of the hashed IP>` – no form content, no clear IP. The file
rotates to `spam.log.1` at 512 KB. Set `spam.log` to `false` to disable. Reading the log
after a few weeks tells you which rule catches what and whether a rule should be tuned.

### Cloudflare Turnstile (optional)

Turnstile is Cloudflare's CAPTCHA replacement: usually an invisible check, sometimes a
one-click „Ich bin ein Mensch“ box, never picture puzzles. It is free and **does not require
the domain to be hosted or proxied by Cloudflare** – only a free account.

1. Sign up / log in at <https://dash.cloudflare.com/>, open **Turnstile**, „Add widget“.
2. Widget name e.g. `reichi.com Kontaktformular`; hostnames `reichi.com` and `www.reichi.com`
   (add the test subfolder host if you test elsewhere); widget mode **Managed**.
3. Copy the **Site Key** and **Secret Key** into `app/config.php`:

```php
'turnstile' => [
    'site_key'   => '0x4AAAAAAA…',
    'secret_key' => '0x4AAAAAAA…',
    'appearance' => 'always',        // or 'interaction-only'
],
```

What changes as soon as both keys are set:

- The form gets a placeholder for the widget. The Cloudflare script
  `https://challenges.cloudflare.com/turnstile/v0/api.js` is loaded **only when the
  visitor focuses or touches the form** – plain page views make no external request.
- The submit button waits for the Turnstile token („Sicherheitsprüfung läuft …“) and then
  submits automatically.
- `contact.php` verifies the token server-side against
  `https://challenges.cloudflare.com/turnstile/v0/siteverify` (cURL or stream wrapper,
  8 s timeout). It **fails closed**: missing/invalid token, wrong hostname/action, or an
  unreachable Cloudflare API → status „Die Sicherheitsprüfung wurde nicht bestätigt“, the
  message is not sent, the reason is written to `spam.log` (`turnstile:<error-codes>`).
- The CSP is widened for exactly two directives: `script-src` and `frame-src` gain
  `https://challenges.cloudflare.com`. Everything else stays `'self'`.
- The privacy page shows an additional „Cloudflare Turnstile“ paragraph and the form's
  privacy note mentions Turnstile. Both disappear again when the keys are removed.
- Without JavaScript the form can no longer be submitted (a `<noscript>` note says so and
  points to e-mail/phone). Without Turnstile the no-JS path keeps working.

`appearance => 'interaction-only'` hides the widget unless Cloudflare needs a click;
`'always'` shows the small „Erfolg“ box, which makes the wait state easier to understand.

Testing without a real account: Cloudflare's documented test keys
`1x00000000000000000000AA` (site) / `1x0000000000000000000000000000000AA` (secret) always
pass, `2x0000000000000000000000000000000AA` (secret) always fails. Never leave them in a
live configuration – the always-pass secret accepts every token.

## Security headers / CSP

Sent from PHP for every page (works on any web server): `Content-Security-Policy`
(`default-src 'none'`, `script-src 'self'`, `style-src 'self'`, `img-src 'self' data:`,
`form-action 'self'`, `frame-ancestors 'none'`, …), `X-Content-Type-Options`,
`X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`, `Cross-Origin-Opener-Policy`.
There are no inline scripts or style attributes anywhere, so no `unsafe-inline`.
The JSON-LD block is a data block and not affected by `script-src`. With Turnstile
configured, `script-src` and `frame-src` additionally allow `https://challenges.cloudflare.com`.

## Local development

```
php -S 127.0.0.1:8080 -t htdocs
# with a fake sendmail for testing the success path:
php -S 127.0.0.1:8080 -t htdocs -d sendmail_path=/path/to/fakesendmail.sh
# reichi.it as it will run on its own domain (document root = htdocs/it):
php -S 127.0.0.1:8082 -t htdocs/it
# rstream.at the same way (document root = htdocs/rstream):
php -S 127.0.0.1:8083 -t htdocs/rstream
# … and as subfolders: http://127.0.0.1:8080/it/ and /rstream/ (get noindex automatically)
```

Note: PHP's built-in server serves unknown extension-less paths through `index.php`
and does not honour `.htaccess`; Apache will return 404 / use `404.php`. The PHP guards
in `app/` work everywhere, so `/app/…` answers 404 locally too.

## Building the upload ZIP

`tools/build-zip.sh` creates `dist/reichi-website-<date>.zip` with one top-level folder
`reichi-website/` containing `htdocs/` (upload its contents), the three docs and
`assets-src/originals/`. It lints all PHP files first, ships `app/config.php` as a copy of
the example (no secrets), and excludes `.git`, runtime data, `tools/` and `dist/`.

## Deploying from the repository (`tools/deploy-ftp.py`)

Instead of the ZIP you can upload the working tree directly. The script needs Python 3.8+
(standard library only) and the credentials in the environment – `REICHI_FTP_HOST`,
`REICHI_FTP_USER`, `REICHI_FTP_PASS` (the Cloud Agent secrets have the same names). The FTP
root of the account must be the web root.

```
python3 tools/deploy-ftp.py list                # recursive listing of the server
python3 tools/deploy-ftp.py diff                # compare with htdocs/, read-only
python3 tools/deploy-ftp.py deploy --dry-run    # what would be uploaded
python3 tools/deploy-ftp.py deploy              # upload what differs, verify sizes
```

It follows the installation chapter above: the server is listed and compared first, files
with the same size are compared by SHA-256 (so unchanged files are not re-uploaded and a
same-size edit is still caught), `app/config.php`, `storage/secret.php` and the runtime data
in `storage/` are never written, nothing is ever deleted (files that exist only on the server
are listed for you to decide), and every upload goes to `<name>.uploading~` first and is
renamed into place. Hashes of verified server files are cached in `.deploy-ftp-cache.json`
(git-ignored) so an interrupted run resumes quickly.

Two host quirks are built in: the server resets TLS 1.3 data connections (TLS is capped
at 1.2), and it refuses passive data connections that do not come from the control
connection's IP. From a network with several outgoing IPs (cloud VMs behind a NAT pool)
ordinary FTP clients therefore hang and leave sessions open until the host's limit of
8 sessions per user is hit; the script reconnects to the same passive port until the server
accepts the data connection, so no session is left hanging. After deploying, open the pages
listed in step 6 above plus `/it/` and `/rstream/` and check that none shows a PHP error.

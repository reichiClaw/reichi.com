# Migration report – reichi.com

Source: `https://www.reichi.com/` and `https://www.reichi.com/impressum/`, fetched on
2026-09-23 (WordPress 6.0.1, WPBakery, Slider Revolution 5.4.8.1, Jetpack image CDN).
Both pages were retrieved completely (HTTP 200, 121 KB / 77 KB of HTML), the rendered
HTML was parsed for text, links, images, `srcset`, `data-lazyload` slider sources and
CSS `background-image` declarations. Nothing from the old installation is used at runtime.

## 1. Audit inventory (old site)

### Pages, paths, anchors

| old | new | note |
|---|---|---|
| `/` | `/` | single page, same anchors |
| `/impressum/` | `/impressum/` | kept |
| `#skills` `#portfolio` `#contact` `#hire` `#bleedingstar` `#rstream` `#clients` | all kept | plus new `#about` `#fotos` `#projekte` |
| `/wp-content/…`, `/feed/`, `/xmlrpc.php`, `/wp-json/…` | 301 → `/` | rule set in `htdocs/.htaccess` (Apache) – must be replicated for nginx |
| – | `/datenschutz/` | new, privacy statement split out of the imprint |
| – | `/404.php` | new error page |

### Content found on the home page (in order)

1. Header: logo icons (black/white PNG, 100 px), nav: Skills, Portfolio, Contact, Hire Me!, BleedingStar, R-Stream, Instagram.
2. Hero (full-height background image `ChristianReichingerFrontpage.jpg`): „CHRISTIAN REICHINGER“, „Sound Engineer | Tour Manager | Instagramer“, Instagram icon link. Duplicated in the HTML for desktop/mobile columns.
3. Skills: „Skills“ / „Knowledge and experience is the key!“ / five items with icon-font icons and empty descriptions: Live Sound Mixing, Live Sound Recording, Travel Organisation, Managing, Publishing / „Focused on mixing and touring with Bands and Artists!“
4. Slider 1 (three stage photos) + „I'm in the Music Industry with more than 10 years of experience!“ / „This is my personal resume“ / German paragraph („Wie würde sich Musik und Reisen besser verbinden lassen …“) / HIRE ME!
5. Clients: „Clients“ / „I rocked the crowd with these cool clients!“ / logo carousel with 12 logos, 10 of them linked.
6. „Sound Engineer, Roadie, Driver and many more...“ / „This is my professional background“ / German paragraph („Angefangen hat alles 2007 …“) / HIRE ME! / Slider 2 (three photos, `dummy.png` placeholders with `data-lazyload`) / caption „FOH für Max the Sax am Metronome Festival Prag“.
7. Portfolio: „Portfolio“ / „Things I've done in the past!“ / three lists: „I mixed FOH for:“ (18 names), „I worked together with:“ (9), „I worked at:“ (20).
8. Contact: address, e-mail, phone, role list, region line, „Worldwide available for jobs.“, square portrait with caption „reichi | Christian Reichinger“.
9. Hire: „Hire me for your next Tour or Concert!“ / „Du braucht einen Tontechniker oder Tourmanager?“ / German paragraph / Contact Form 7 (name*, e-mail*, phone*, subject, message) with reCAPTCHA.
10. BleedingStar: logo, „Label, Distribution, Rental and Services.“, link. R-Stream: logo, „Live streaming.“, link.
11. „Touring is my passion.“ / „I'm in the Music Industry with more than 10 years of experience!“
12. Footer: Instagram icon, Impressum link, scroll-to-top.

External destinations: supervision-music.at, maxthesax.at, soul-sanity.com, summa-rock.de, sonic-vt.at, scorpiosmykonos.com, ituepferider.at, stadlmusi.at, hoamspue.at, facebook.com/sandusky.live, bleedingstar.at, rstream.at, instagram.com/the_reichi. Third-party resources loaded by the old site: Google Analytics (UA-17783211-1), Google Fonts (Raleway, Roboto Slab), Jetpack/i0.wp.com image CDN, reCAPTCHA.

### Imprint page

Business details (name, address, phone `+43 664 4385462`, e-mail, UID `ATU67362668`), four alias domains, general disclaimer paragraphs (liability, links, copyright), a long legacy privacy text covering Google Analytics, Google Maps, Facebook, Google+, Twitter, YouTube, Pinterest, LinkedIn, XING, Instagram plugin, Amazon affiliate, Google AdSense, right of access, and image credits: „Christian Reichinger / Portrait Fotos: Martin Mühlbacher – mdot.at / MW Design – MichaelaWiesinger.at“.

## 2. What was kept, consolidated or changed

### Kept verbatim or near-verbatim

- All 18 + 9 + 20 reference names, in the original three categories, in the original order.
- All 12 client logos with their links (two had no link on the old site: Freundlich & Kompetent, Prague Metronome Festival – still unlinked).
- BleedingStar and R-Stream with their one-line descriptions and links.
- Contact block: address, e-mail, phone, role list, region line, „Worldwide available for jobs.“
- Source headlines used as-is where they carry personality: „Knowledge and experience is the key!“, „Focused on mixing and touring with Bands and Artists!“, „Things I've done in the past!“, „I rocked the crowd with these cool clients!“, „Hire me for your next Tour or Concert!“, „Contact me!“, „Touring is my passion.“, „Sound Engineer, Roadie, Driver – and many more …“.
- Role line „Sound Engineer | Tour Manager | Instagramer“ (hero).
- Photo caption „FOH für Max the Sax am Metronome Festival Prag“ (applied to the three slider images that carried it).
- Imprint business details, alias domains, disclaimer/liability/copyright paragraphs, image credits.

### Consolidated / edited

- The two biography blocks („personal resume“ and „professional background“) were merged into one story under *Über mich*, keeping every fact: start in 2007 as manager/roadie/driver, growing events, sliding into the sound-engineer role, festivals to living rooms, international touring today.
- Grammar/spelling fixes in the German copy („Du braucht“ → „Du brauchst“, „auf anhieb“ → „auf Anhieb“, „Zehn Jahre Später“ …), punctuation normalised.
- Time-bound statements replaced with timeless ones: „Seit über Zehn Jahren“ / „more than 10 years of experience“ → „Seit 2007“; „Zehn Jahre später bin ich international unterwegs“ → „heute international mit Künstlern unterwegs“. No new numbers were introduced.
- Accidental duplication removed: hero text was in the HTML twice (desktop/mobile columns), the slider placeholder `dummy.png` appeared six times, „I'm in the Music Industry …“ appeared twice.
- Skills: each of the five items got a one-sentence explanation derived only from facts on the old site (FOH for bands/artists on festivals and in clubs; live recording; travel planning from years as roadie/driver; tour management; publishing via the BleedingStar label). The icon-font icons were replaced with numbering.
- „Portfolio“ became the eyebrow, „Referenzen“ the section title; list headings translated to German with the exact category meaning preserved (`FOH gemischt für`, `Zusammengearbeitet mit`, `Festivals & Venues`).
- Phone displayed in international format `+43 664 4385462` (as on the imprint) instead of `06644385462`.
- Impressum: „wir“ → „ich“ (sole proprietor), otherwise unchanged. The privacy portion moved to `/datenschutz/` and was **rewritten** – see below.
- Footer: nav, imprint, privacy, Instagram, project links, photo credits, roles.

### Intentionally dropped

- Google Analytics, Google Fonts, reCAPTCHA, Jetpack image CDN, WordPress feeds/oEmbed/xmlrpc links, WPBakery/Slider Revolution markup, „Scroll“ to-top link, icon fonts.
- Legacy privacy sections about Google Analytics, Google Maps, Facebook/Google+/Twitter/YouTube/Pinterest/LinkedIn/XING/Instagram plugins, Amazon affiliate and Google AdSense – none of these technologies exist on the new site. Keeping the text would describe processing that does not happen.
- The old form required a telephone number; it is optional now (not necessary to process an inquiry).
- Automatic slideshows; the same photos are shown as static compositions and a gallery.

### Language

German is the primary language for descriptive copy, interface, form and legal pages.
English source headlines and industry terms were kept where they are part of the
personal tone. No language switch was added (the old site did not have full English
copy either).

## 3. Images

See `ASSETS.md` for the full manifest. Summary: 8 photographs, 14 logos and the favicon
set were downloaded from the original `wp-content/uploads` paths (one via the i0.wp.com
proxy because the direct URL timed out). `dummy.png` slider placeholders were not
migrated; their real sources were resolved through `data-lazyload`. All delivery
files are local JPEG + WebP variants with explicit dimensions and `srcset`/`sizes`;
portrait crops exist for the two images that need a different mobile composition.

## 4. Technical changes

| topic | old | new |
|---|---|---|
| stack | WordPress + 3 plugins + jQuery | PHP templates, plain CSS/JS |
| fonts | Google Fonts | system font stacks |
| images | i0.wp.com proxy, lazy loader | local `<picture>` with WebP/JPEG |
| form | Contact Form 7 + reCAPTCHA | own PHP handler, honeypot + time trap + rate limit |
| analytics | Google Analytics | none |
| cookies | GA + WP | one session cookie for the form |
| headers | – | CSP and security headers from PHP |
| hosting | WordPress install in the web root | plain files in the web root, uploadable via FTP; `app/` and `storage/` blocked by `.htaccess` + PHP guards |
| language attr | `en-US` | `de` |
| structured data | – | `Person` JSON-LD from visible facts only |

## 5. Checks performed (local, PHP 8.3.6 built-in server, Chrome headless)

- `php -l` on every PHP file – no syntax errors.
- Pages `/`, `/impressum/`, `/datenschutz/`, `/404.php` render; no PHP warnings.
- Screenshots at 390, 768 and 1440 px width, plus no-JS and reduced-motion runs:
  no horizontal overflow, no console errors, no failed requests, **zero external requests**.
- Mobile navigation: toggle works, focus moves into the menu, Escape closes and returns focus.
- Skip link appears on first Tab; focus ring visible on interactive elements.
- All legacy anchors land below the sticky header (desktop and mobile).
- Lightbox: opens via click, keyboard arrows, Escape closes, focus returns to the trigger; images remain plain links without JS.
- Contact form: empty/invalid submission → field errors + preserved input; wrong CSRF token → explicit message; honeypot → silent fake success without mail; mail disabled → honest failure message; mail enabled with a fake `sendmail` → message accepted with correct `From`/`Reply-To`/UTF-8 subject; header-injection payloads in name/subject collapsed to spaces, injected e-mail rejected; rate limit → 4th submission within the window blocked, file contains only timestamps under an HMAC key; `GET /contact.php` → 303 to `/#hire`.
- Subfolder installation (`/new/` next to a simulated WordPress root that answers every unknown URL): all links, assets, `<picture>` sources, preload, form action and the 303 redirect carry the prefix; CSS/JS load, lightbox and legal pages work, `noindex` is set; no request reaches the WordPress root. Root installation unchanged (no prefix, no `noindex`).
- Shared-hosting layout: direct requests to `/app/*.php`, `/app/templates/*` and `/storage/secret.php` answer 404 or an empty page **without** `.htaccess` (PHP guards); the secret is created automatically in `storage/secret.php` on the first visit and stays stable.
- Spam protection (after the first real spam mail arrived through the form): the content filter was exercised with `curl` and the fake `sendmail` – ordinary inquiries with and without JavaScript and with one link (JS) are sent; one link without JavaScript or with a wrong `js_token`, two links, a blocked term, an HTML link, a mostly-Cyrillic message, a URL as name and a digits-only name are rejected with the visible „Werbung“ status and logged as `filter:links|term|markup|script|name`; the second honeypot and the time trap answer with the fake success and log `honeypot`/`too-fast`. With Turnstile **off**, the pages make zero external requests and the CSP is unchanged.
- Cloudflare Turnstile with Cloudflare's documented **test keys** (headless Chrome): no request to Cloudflare before the form is touched; the script loads on first focus; a token is obtained and the message is accepted (one mail written); a POST without token and a POST verified against the always-fail test secret are rejected with the „Sicherheitsprüfung“ status, no mail, log entry `turnstile:…`; the CSP contains `https://challenges.cloudflare.com` only in `script-src` and `frame-src`, and only while keys are configured; the privacy page shows the Cloudflare paragraph only then. Turnstile rendered without any CSP violation.
- Hero head animation (`hero_visual => 'animation'`, Chrome headless with an emulated mouse): canvas appears at exactly the photo's box at 390/768/1440 px (1:1, 4:5, 1:1), all 64 frames + `center.webp` load only after `load`, every canvas pixel is fully opaque and the corner matches `#010101`, six probe directions render six distinct poses, the pointer over the face shows the centre frame, a 180° cursor jump sweeps through the half circle in ~11 frame changes (~230 ms); touch emulation (phone and tablet) downloads the original photograph instead of `center.webp`, shows its credit and loads **no** frames; reduced motion and no-JS on a mouse device load no frames and show the still; photo mode renders HTML identical to the previous version (only the CSRF token differs).
- reichi.it (`htdocs/it/`, PHP 8.3.6, Chrome headless): served both as its own document root
  (`-t htdocs/it`, simulating the mapped domain) and as subfolder `/it/` of reichi.com. In
  both cases page, Impressum, Datenschutz and 404 render without PHP warnings, zero external
  requests, no console errors, no horizontal overflow at 390/820/1440 px; canonical and
  `og:url` are always `https://reichi.it/…`; the subfolder variant carries `noindex`, the
  document-root variant does not. Form: invalid submission → field errors, the selected
  subject stays selected; valid submission → 303 to `/#anfrage`, one mail written by the
  fake `sendmail` with `To: reichi@reichi.it`, `From: reichi.it Website <website@reichi.it>`,
  subject prefix `[reichi.it]` and body „Neue Anfrage über reichi.it“. With
  `sites.it.enforce_host = 'reichi.it'` requests with another `Host` header answer 301 to
  `https://reichi.it/<path>` (query string kept, local `/it` prefix stripped); with the
  matching host nothing redirects. Network hero: packets are drawn without any pointer,
  the pointer glow appears on mouse move, reduced motion leaves the canvas empty. Colour
  contrast of the light theme computed: accent text `#00705f` 5.4:1 (the electric
  `#00e6c3` itself is 1.4:1 and is only used for fills, lines and glows, never for text),
  body grey 7.9:1, caption grey 5.3:1 on the paper background, ink on the electric accent
  (selection, skip link) 11:1, white on the red button 4.68:1.
  reichi.com's HTML stays identical to the previous version (normalised for CSRF token,
  asset versions, whitespace) apart from the new third project card.
- Lighthouse 12 (local server, no network latency): home page mobile and desktop
  Performance 100 / Accessibility 100 / Best Practices 100 / SEO 100; imprint and privacy
  pages Accessibility/Best Practices/SEO 100. Production numbers will differ slightly
  (real latency, compression settings of the host).

### Not checked / not possible here

- Real e-mail delivery (no MTA in the sandbox) – must be tested on the hosting.
- Apache `.htaccess` behaviour (built-in PHP server ignores it) – every directive is wrapped
  in `<IfModule>` and `Options` is avoided because shared hosts often forbid it; verify once
  on the server that `/app/content.php` returns 403/404 and `/404.php` is used for unknown paths.
- Whether the host's PHP user may write into `storage/` with the uploaded permissions.
- Behaviour on the hoster's exact PHP version and `sendmail_path`.
- Safari/Firefox rendering (only Chromium was available); the CSS uses widely supported
  features (`aspect-ratio`, `clamp()`, `svh`, `<dialog>`, `text-wrap` with graceful fallback).
- Turnstile with **real** keys on the live host (only Cloudflare's test keys were available
  here), and how much of the actual bot traffic the built-in filter stops – read
  `storage/logs/spam.log` after a few weeks.
- reichi.it on the real hosting: whether the panel lets the domain point at the `it/`
  subfolder (step list in `README.md`), whether `it/.htaccess` is evaluated (the 404 rewrite
  is the only thing that depends on it), and the mail accounts on the reichi.it domain.

## 6. Open items requiring owner or hoster confirmation

1. **Business data**: name, address (Maria Aich 3, 4971 Aurolzmünster), phone, e-mail, UID `ATU67362668`, and the four alias domains were taken from the old imprint – confirm they are current.
2. **Hosting details** for the privacy statement (`[BESTÄTIGEN]` marks in `htdocs/datenschutz/index.php`): provider name and seat, log retention, whether the mail server is the hoster's or an external mail provider, retention period for inquiries.
3. **Mail setup**: `mail_from` must exist / be allowed on the domain (SPF, DKIM, DMARC); set `mail_enabled => true` and test.
4. **Photo credits**: the hooded and studio portraits and the club photo carry EXIF `media.dot`/Martin Mühlbacher; the Prague series carries an MW Design watermark; the blue open-air photo carries `StageShots.at | Christian Reichinger`. The large red-lit stage photo (`11059538_…_o-1.jpg`, a Facebook export) has **no embedded credit** – the photographer and usage rights should be confirmed. Publication on the old site is not proof of a licence for the new one.
5. **Logo usage**: 12 client/festival logos and the two project logos are reused as on the old site. The R-Stream card now shows a two-colour rendering of the owner's own logo (traced from the original by `tools/build-rstream-brand.py`; hexagon in rstream.at's violet, „STREAM“ in the site's ink) instead of the CSS-inverted black PNG.
6. **Legal review**: the imprint and privacy texts describe the implementation accurately, but no legal compliance is guaranteed; have them checked if desired.
7. **Redirects/HTTPS**: activate HTTPS in the hosting panel, then either its „force HTTPS“/domain-forwarding option or the commented redirect block in `.htaccess`; configure alias domains.
8. **Search Console** (SEO-08): verify the domain property, submit the sitemap, check indexing – steps in `README.md`, section *Search Console*.
9. **Description texts of the five skills** are short interpretations of the old one-word items – adjust wording in `app/content.php` if anything reads too broad.
10. **Head animation**: `hero_visual` ships as `'photo'`. If you switch to `'animation'`, confirm who made the source video / whether the frames may be published and set `hero.animation.credit` in `app/content.php` (currently `null`, credit line hidden). Not measured here: the extra ~1.6 MB on desktop over a real connection, and the feel with a physical mouse.
11. **Spam protection**: the built-in filter is active as shipped. Decide whether to enable Cloudflare Turnstile (free account, two keys in `app/config.php`, steps in `README.md`, section *Spam protection*); if enabled, review the generated „Cloudflare Turnstile“ paragraph on the privacy page. Check `storage/logs/spam.log` occasionally and adjust `spam.blocked_terms` / `spam.reject_scripts` if legitimate inquiries are caught.
12. **reichi.it – facts to confirm before go-live**: the texts in `app/content-it.php` use only
    what was confirmed (same media owner, `reichi@reichi.it`, since 2007 in live production,
    UniFi as main brand with Cisco and other common vendors, customers festivals /
    production companies / corporate, reference Woodstock der Blasmusik). Please check the
    **scope wording of the reference** („Event-IT für das Woodstock der Blasmusik im
    Innviertel“ – years, what exactly, whether the festival agrees to be named and linked to
    `woodstock.at`) and the service bullets (e.g. „zweite Leitung als Reserve“,
    „Streaming-Anbindung“) against what you actually offer. No prices, no numbers, no
    further clients were added. The Impressum states the same business data; the privacy
    statement's `[BESTÄTIGEN]` marks apply to reichi.it as well (same hosting).
13. **reichi.it – domain, mail, redirect**: map the domain to the `it/` folder, create
    `reichi@reichi.it` and `website@reichi.it`, test an inquiry, then set
    `sites.it.enforce_host` (`README.md`, section *reichi.it*). The canonical host is
    `https://www.reichi.it/`, same as the other two sites. The link „reichi.it“ in the
    projects row of reichi.com points there.
14. **rstream.at – facts to confirm before go-live**: the texts in `app/content-rstream.php`
    use only what is known (same media owner, `office@rstream.at`, same phone and address,
    since 2007 in live production, the old site's one line „Live streaming.“). The service
    bullets describe a typical live-stream production (multi-camera, vision mixing, lower
    thirds, encoding to YouTube/Vimeo/Facebook or an own player, bonded/backup internet
    together with reichi.it, ISO recording, short edits) – **please check them against what you
    actually offer** and strike what you do not. No references, numbers, platforms you are
    contracted with, or equipment lists were added; the „Einsatzbereiche“ cards are use cases,
    not customers. Once there are confirmed productions, a reference section can replace or
    join the use cases (same card template as reichi.it, `reference` classes). The Impressum
    states the same business data; the privacy statement's `[BESTÄTIGEN]` marks apply to
    rstream.at as well (same hosting). The old rstream.at (WordPress) currently answers with
    an empty 404 page, so nothing was migrated from it.
15. **rstream.at – domain, mail, redirect**: map the domain (with the `www` alias; the
    canonical host is `www.rstream.at` as linked from reichi.com) to the `rstream/` folder,
    create `office@rstream.at` and `website@rstream.at`, test an inquiry, then set
    `sites.rstream.enforce_host` (`README.md`, section *rstream.at*). If you prefer the bare
    domain, change `sites.rstream.base_url`, `rstream/robots.txt` and `rstream/sitemap.xml`
    accordingly. The rstream.at cards on reichi.com and reichi.it already carry the new
    positioning („Livestream-Produktion: Mehrkamera, Bildregie und Übertragung …“) and the
    traced light logo; their link points at `https://www.rstream.at/`, which shows the old
    WordPress 404 until the domain is mapped.

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

This is the **public** multi-project repository for **cestina20.cz** (Čeština 2.0 — a Czech language dictionary site running on WordPress). It holds web pages that are destined for the live site and serves as a GitHub Pages preview source.

Interní věci (prezentace, rozpracované drafty, interní nástroje, byznys poznámky) **nepatří sem** — žijí v odděleném privátním repu `cestina20-interni`. Před chystáním čehokoli nového se vždycky zeptej Martina, jestli to patří do veřejného nebo privátního repa.

Each project lives in its own directory and produces standalone `.html` files deployed alongside or within the WordPress site. The live WordPress site is at `https://cestina20.cz`. Its theme CSS and JS are loaded directly from the live CDN — no local build step exists.

## Directory structure

```
cestina20/
├── CLAUDE.md               # this file
├── sdilene/                 # shared reference assets (do not edit)
│   ├── style.100.min.css    # local copy of the theme CSS
│   └── vzor-stranka.html    # reference page exported from WordPress
├── prazsky-literarni-kviz/  # PLK landing page project
│   ├── index.html
│   └── assets/
│       ├── praha.jpg            # hero background (1000x750, 236 KB)
│       ├── nahled-otazky.png    # original screenshot (do not serve directly)
│       ├── nahled-otazky-560.jpg # optimized screenshot (kept as fallback, not used in HTML)
│       ├── ukazka-hry.MP4       # original screen recording (do not serve directly)
│       ├── ukazka-hry-web.mp4   # compressed video for mockup (7.5 MB, h264/aac)
│       ├── og-image.png         # OG image original (1200x630)
│       ├── og-image.jpg         # OG image optimized (200 KB)
│       └── mapa-trasy.jpg       # route map screenshot (1900x1188, 625 KB) – no longer used in HTML, replaced by Leaflet map
├── prednasky/               # Přednášky o češtině – landing page (rozpracováno, Jekyll-excluded)
│   ├── index.html
│   └── assets/
│       └── martin-kavka.jpg # bio foto (800×533, optimalizováno z 15MB originálu)
├── report/                  # Report Jak mluví Česko – landing page (GENEROVANÁ z privátního repa, Jekyll-excluded)
│   ├── index.html           # needitovat ručně, viz sekce Product: Report Jak mluví Česko
│   ├── robots.txt
│   ├── sitemap.xml
│   └── assets/              # obálka ukázkového vydání, bio foto, OG obrázek (1200×630)
├── prihlaseni-newsletter/   # Newsletter signup widget (Jekyll-excluded, čeká na programátora)
│   ├── index.html           # demo + zdroj embed snippetu pro WordPress (snippet má logo inline jako base64 data URI = samonosný)
│   └── assets/
│       └── logo-cestina20.png  # brand logo pro demo (žlutá hvězda)
├── _config.yml              # Jekyll config – exclude pro hand-off složky
└── .gitignore               # .DS_Store apod.
```

Each project has its own `index.html` and `assets/` directory. Shared resources (theme CSS, reference page) live in `sdilene/`.

## How to work with these files

Open a project's HTML directly in a browser:
```
open prazsky-literarni-kviz/index.html
```

There is no build process, bundler, or package manager. All CSS is loaded from:
```
https://cestina20.cz/wp-content/themes/cestina20/css/style.100.min.css?ver=145
```

Asset paths in HTML/CSS are relative to the project's `index.html` (e.g. `assets/praha.jpg`).

## Visual style rules

- **Never edit** `sdilene/style.100.min.css`. It is a read-only reference.
- New page-specific styles go in a `<style>` block inside the HTML file, using a page-specific CSS prefix (e.g. `plk-` for the kvíz page) to avoid collisions with the theme.
- Theme color palette: header/nav background `#223276` (dark navy); button gradient `#15851d` → `#319f39` (green).
- The `.button` class from the theme gives the standard green CTA button. Use it for all primary CTAs.
- Key layout classes from the theme: `.container` (max-width 950px), `.content__list` (white card with border, `padding: 20px 25px`), `.header`, `.footer`.
- The sidebar (`.sidebar`) is 310px wide and uses `position: absolute`. For full-width landing pages, set `padding-right: 0` on `.content__inner` and omit the sidebar entirely.
- The theme renders custom bullets on `ul li` via `::before` (filled dot) and `::after` (outer ring), not via `list-style`. To suppress them on a custom list, use `display: none !important` on both pseudo-elements and `padding: 0 !important` on the `li` to remove the `padding-left: 30px` the theme adds. Cleaner alternative for embedded widgets: skip `<ul>/<li>` entirely and use `<div>` based lists – theme rules don't match.
- The theme styles every `<button>` element: `text-transform: uppercase`, `box-shadow: 0 1px 3px rgba(0,0,0,.35)`, `padding: 10px 18px`, `line-height: 1.15`, gradient background. For custom-styled buttons explicitly override these (`text-transform: none`, `box-shadow: none`, explicit `padding` + `height`), otherwise the button will render UPPERCASE and taller than expected. The same gradient + uppercase rule also applies to `.button` class.

## Page structure for standalone HTML pages

To match the look of a standard cestina20.cz subpage, include these elements in order:

1. **`<header class="header">`** — logo, claim, desktop search form (with spinner markup), `#header__menu__button`, „Přidat slovo" button.
2. **`#menu__wrap.menu__wrap`** — left nav (Slovo dne, Dle abecedy dropdown, Nejoblíbenější, Nově přidaná) + right nav (rozbalovací „Více", O Češtině 2.0, Kontakt — viz poznámka o menu níž).
3. **`#submenu__wrap.submenu__wrap`** — the "Dle abecedy" letter picker (A–Z horizontal strip). This is a **separate div** after `menu__wrap`, not nested inside it. The theme JS toggles its visibility when "Dle abecedy" is clicked. Uses `.submenu` class (not `.sub-menu`). The `sub-menu` ul inside `menu__letters` li is kept for mobile; the `submenu__wrap` is the desktop letter bar.
4. **`.header__search__wrap--mobile`** — mobile search form (hidden on desktop by the theme CSS).
4. **Hero or page content** — for landing pages, a full-width hero sits directly after the nav bar. Use a lighter blue (e.g. `#2d4ea8`) for the hero so it contrasts with the darker header (`#223276`). Background images use a semi-transparent dark overlay via CSS gradient (`rgba(26,38,96,0.72)`) to keep white text readable.
5. **`<footer class="footer">`**

**Menu „Více“:** Pravá část navigace živého webu má rozbalovací položku `Více` (Report Jak mluví Česko / Přednášky pro školy / Pražský literární kvíz / Kniha Hacknutá čeština / TV pořad Hacknutá čeština), stav k 29. 11. 2026. Menu se mění ve WordPressu (Vzhled → Menu); podstránky `report/`, `prednasky/` a `prazsky-literarni-kviz/` mají jeho statickou kopii, takže **po změně menu ve WordPressu je potřeba upravit ji na všech třech** (u reportu ve vzoru v privátním repu `cestina20-interni`, `report/vzor/podstranka.html`, a stránku přegenerovat).

Load these scripts before `</body>` for navigation (hamburger menu, dropdowns, live search) to work:
```html
<script type="text/javascript">
var ef_string = {"ajax_url":"https:\/\/cestina20.cz\/wp-admin\/admin-ajax.php","template_directory":"https:\/\/cestina20.cz\/wp-content\/themes\/cestina20"};
</script>
<script src="https://cestina20.cz/wp-includes/js/jquery/jquery.min.js?ver=3.7.1"></script>
<script src="https://cestina20.cz/wp-includes/js/jquery/jquery-migrate.min.js?ver=3.4.1"></script>
<script src="https://cestina20.cz/wp-includes/js/hoverintent-js.min.js?ver=2.2.1"></script>
<script src="https://cestina20.cz/wp-content/themes/cestina20/js/min/script.100.min.js?ver=145"></script>
```
The theme JS (`script.100.min.js`) depends on jQuery and hoverintent. The `ef_string` config object must be defined before the theme JS runs.

## Image optimization

- Do not serve original full-size assets directly. Resize to the needed display size (2x for retina) and convert to JPEG with quality 85%.
- Preferred: global skill `/fotopipeline` — `python3 ~/.claude/skills/fotopipeline/fotopipeline.py original.png -o assets/<projekt>/optimized --max 1000 --jpeg-q 85 --formats jpg` (handles HEIC and EXIF rotation; `sips -Z 1000 … -s formatOptions 85` still works as fallback).
- Each project's `assets/` directory holds both originals and optimized versions. Reference the optimized versions in HTML/CSS.

## Video optimization

- Compress screen recordings with `ffmpeg` before serving. Target: single-digit MB for a ~1 minute screencast.
- Example: `ffmpeg -i original.MP4 -c:v libx264 -crf 28 -preset slow -c:a aac -b:a 128k output-web.mp4`
- Use a different output filename than the input to avoid macOS case-insensitive filesystem conflicts.

## Phone mockup (PLK)

The `.plk-mockup` CSS component simulates an iPhone frame around a video. Key values tuned for iPhone 14 screen recordings at 1170×2532 px:

- Base mockup size: `280 × 606px`; large variant `.plk-mockup--large`: `320 × 693px`
- `border-radius: 56px` on the frame — do not reduce
- Video uses `clip-path: inset(2px 2px round 56px)` to prevent light background bleeding through corners. The 2px inset keeps the black border visually symmetric around the video
- Video uses `autoplay loop muted playsinline` and `object-fit: cover`
- Video playback rate set to `0.85` via JS to smooth out screen recording jitter
- The mockup is now in a standalone full-width section (`.plk-video-feature`) positioned right after "Rychlý přehled", not in a two-column layout

## Deployment

This is a **public** repository deployed via GitHub Pages at `https://martinkavka.github.io/cestina20/` (legacy Jekyll build z `main`, root path). To update after changes:
```bash
git add .
git commit -m "Popis změny"
git push
```
Pages update automatically within 1–2 minutes.

GitHub Pages je jen náhled. Živé podstránky běží na Apache hostingu mimo GitHub a nahrávají se ručně: kvíz na `kviz.cestina20.cz`, přednášky na `prednasky.cestina20.cz`, report na `report.cestina20.cz`. **Push sám nic živého nezmění.**

**Pozor: tahle repa je veřejná.** Všechno, co se pushne na `main`, je veřejně čitelné na GitHubu — i to, co `_config.yml` vyloučí z Jekyll buildu (`_config.yml` řeší jen publikaci na github.io, ne browsovatelnost repa). Cokoli interního (prezentace, rozpracované drafty, byznys strategie, klientská data) **nepatří do tohohle repa vůbec** — jde do privátního `cestina20-interni`. Před chystáním nové věci se vždy zeptej Martina, jestli je public nebo private.

## Header padding

Do NOT override `.header` padding globally — the theme manages header padding differently per breakpoint via media queries. A global override breaks the mobile layout (logo gets pushed down). If you need extra space between header and hero, use padding/margin on the hero element itself, not on `.header`.

## Product: Pražský literární kvíz (PLK)

- Contact email: `info@hados.cz`
- Created by Martin Kavka and Roman Věžník (Čeština 2.0)
- **Živá stránka běží na `kviz.cestina20.cz`** (Apache hosting jako cestina20.cz, mimo GitHub Pages). Push do `main` ji **neaktualizuje** – `prazsky-literarni-kviz/index.html` nahrává Martin ručně. Po nahrání ověř na živé URL (`curl` s cache-busting parametrem, `last-modified`).
- All purchases go through a **Benosaurus iframe** pointing at `https://benosaurus.cz/objednavka/plk1-8d005281?embed=1&teamy=1&studenti=30`. The iframe renders the full order form directly inline (no modal): konfigurátor (slider týmů, počet studentů, ceny, teploměr zábavnosti), fakturační údaje, a podle počtu týmů buď „Zaplatit kartou" + sekundární „Chci fakturu místo toho" pro 1 tým, nebo „Odeslat objednávku" (faktura, ARES autofill IČO) pro 2+ týmů. There is **no separate `.plk-cta` Stripe button on the page** — the iframe is the only purchase entry point.
- **Všechna tlačítka „Koupit kvíz"** (hero, inline pod mapou, sticky na mobilu) jsou kotvy `href="#objednavka"` na wrapper iframu (`.plk-config#objednavka`), ne externí odkazy. Starý Aharta Stripe odkaz (`go.aharta.com/api.stripe.php…`) se nepoužívá – do 30. 11. 2026 v nich omylem zůstal. Formulář zvládá i víc týmů (faktura), takže copy nemá posílat „Více týmů? Napište na e-mail".
- Pricing: degressive per-team pricing (990 Kč for 1 team down to 310 Kč/team for 10 teams); key messaging uses "od 33 Kč / student" as the anchor price (example: 30 students → 5 teams → 1 950 Kč → 65 Kč/student)
- Time limit: 12 hours (full day) — emphasize that there is no rush
- Route: Staroměstské náměstí → Pražský hrad, 6 km, 20 stops, ~3 hours walking; route is recommended, not mandatory
- Target audience for copy: **teachers** (they buy), not students (they play). Frame benefits for the decision-maker.
- Key selling point vs. competition: no reservation needed — buy and go anytime

### PLK page components

- **Price comparison cards** (`.plk-comparison`): 4 cards in a row comparing PLK price with other Prague activities (tour guide, museum/gallery, airport excursion). PLK card highlighted green with "Nejlepší volba" badge. Below: "Bez rezervace" note in green.
- **Benosaurus order iframe** (`.plk-config` wrapper around `<iframe class="plk-config__iframe">`): Sits right below the price comparison inside the same `.plk-section`. Iframe má pevně CSS `height: 1100px; max-height: 1500px;` jako základ. Listener na `postMessage({type: 'benosaurus-resize', height})` z origin `https://benosaurus.cz` výšku jemně doladí, ale **vstup se klampuje** přes `Math.max(400, Math.min(1500, height))` a updatuje se jen když se hodnota liší o víc než 4 px od aktuální. **Bez tohoto klampování + tolerance** by docházelo k feedback loopu: body uvnitř iframu má `min-h-full`, takže `scrollHeight` roste s iframem, posílá vyšší hodnotu, iframe roste dál — donekonečna. Nezjednodušuj protokol zpátky na `height + 20`. `allow="payment"` je nutné pro Stripe / Apple Pay. Initial query params `teamy=1&studenti=30` jsou jen výchozí stav.
- **Interactive route map**: Leaflet.js map (CARTO Voyager tiles) replacing the static `mapa-trasy.jpg`. 20 numbered stop markers with GPS coordinates from OpenStreetMap Nominatim. Walking figure (🚶) animates along the route on scroll-into-view; stops light up sequentially as the figure arrives. No route lines drawn (they'd cut through buildings).

### PLK route stops (exact GPS from Nominatim)

1–9: Staroměstské náměstí (clustered around center 50.08745, 14.42097)
10–11: Stavovské divadlo (50.08596, 14.42364)
12: U Fleků (50.07874, 14.41702)
13: Národní divadlo (50.08086, 14.41357)
14: Kavárna Slavie (50.08154, 14.41324)
15: Betlémská kaple (50.08435, 14.41750)
16: Karlův most (50.08663, 14.41015)
17: Werichova vila (50.08540, 14.40802)
18: Chrám sv. Mikuláše (50.08797, 14.40322)
19: Dům U Dvou slunců, Nerudova 47 (50.08848, 14.39722)
20: Socha TGM – Hradčanské nám. (50.08959, 14.39767)

### External JS dependencies (PLK)

- **Leaflet 1.9.4** — loaded from unpkg CDN (CSS + JS) with SRI hashes. Used for the interactive route map only. `scrollWheelZoom: false` to prevent hijacking page scroll.
- **Benosaurus order iframe** — `<iframe src="https://benosaurus.cz/objednavka/plk1-8d005281?embed=1&teamy=1&studenti=30" allow="payment">`. Iframe je cross-origin (Benosaurus běží na `benosaurus.cz`), takže host CSS dovnitř nesahá – vzhled formuláře plně řídí Benosaurus. Resize protokol: iframe posílá `postMessage({type: 'benosaurus-resize', height: <px>})`, parent posluchač nastavuje `iframe.style.height` (s klampováním, viz výše). Benosaurus je projekt Romana Věžníka — pokud iframe začne dělat něco divného, problém je skoro vždy na Benosaurus straně, řeš s Romanem, nehrabej do HTML.

## Product: Přednášky o češtině (`/prednasky`)

Landing page pro objednávání **interaktivních přednášek o češtině** pro ZŠ, SŠ, knihovny a kulturní centra. Cílovka = **učitelé** (oni rozhodují a objednávají), ne studenti. Stránka **běží na `prednasky.cestina20.cz`** (Apache hosting mimo GitHub Pages, nahrává Martin ručně), proto zůstává v `_config.yml` exclude listu. `noindex` odstraněn 29. 9. 2026 – po spuštění v něm omylem zůstal. Page-specific CSS prefix: `pred-`.

**Kontaktní e-mail je `jsem@martinkavka.cz`** (ne `ja@cestina20.cz` jako zbytek webu) – přednášky jsou Martinova osobní služba. Adresa je v hero odkazu a v JS proměnné `EMAIL`.

### Pozicování a tonalita

- **„Bavit, ne přednášet."** Martin nechce být v copy stylizovaný jako akademik / expert. Autoritu dělají credentials (slovník, kniha, TV seriál) – copy zůstává hravé, lidské, srozumitelné pro učitele.
- **„Interaktivní přednáška, ne beseda."** Slovo *beseda* signalizuje učiteli volnou diskuzi, která ve třídě nefunguje. Stránka konzistentně používá *přednášku* / *interaktivní přednášku*, ale tuhle distinkci na stránce explicitně nevysvětluje.
- **Obsah je proměnlivý, ne fixní program.** Stránka záměrně neslibuje pevné penzum témat – každá přednáška se ladí na míru, konkrétní zaměření se domlouvá předem (e-mailem nebo krátkým hovorem). Copy je důsledně v 1. osobě („účtuju", „počítám", „pošlu vám").

### Cenový model

Ceny jsou **bez DPH**; u každé hodnoty v tabulce i v kalkulačce je menším šedým písmem i cena s DPH (21 %). Přednášky fakturuje Martin Kavka osobně jako plátce DPH (faktura na školu, splatnost 14 dní).

- **1 třída v jednom dni:** 5 000 Kč / třída → 5 000 Kč
- **2 třídy:** 4 500 Kč / třída → 9 000 Kč
- **3 třídy:** 4 000 Kč / třída → 12 000 Kč
- **4 třídy:** 3 500 Kč / třída → 14 000 Kč – maximum v jednom dni, v tabulce zvýrazněno zeleně
- **Víc než 4 třídy:** v kalkulačce nedosažitelné. Anti-merging klauzule: **max 30 žáků na třídu**, spojení dvou tříd se počítá jako dvě přednášky.
- **Cestovné:** Po Praze zdarma (uživatel zadá 0 km). Mimo Prahu 5 Kč za každý ujetý kilometr, tam i zpět (`travel = distance * 2 * KM_RATE`).

### Struktura stránky (sekce shora dolů)

1. **Hero** – H1 *„Přednáška o češtině, jakou jste ve škole ještě neměli"*. Metadata strip *„Pro 2. stupeň ZŠ, SŠ a knihovny · od 100 Kč na žáka"*. Primární CTA *„Spočítejte si cenu pro školu"* skroluje na `#kalkulacka`, sekundární je přímý `mailto:`.
2. **Pro koho to je** – 4 audience karty (ZŠ 2. st., SŠ, knihovny, kulturní centra).
3. **Každá přednáška je jiná** – 2 odstavce: obsah je proměnlivý (příklady: nová slova, překlady neusazených výrazů, slang) a domlouvá se společně předem. Žádné dlaždice ani fixní témata.
4. **Jak přednáška probíhá** – `<h2>` + 3 bullety (45 až 90 minut / interaktivní prvky / prostor na otázky).
5. **Kolik to stojí** – tabulka tier cen + 2 callouty (cestovné, max 30 žáků) + h3 „Spočítejte si cenu pro vaši školu" + interaktivní kalkulačka (`#kalkulacka` míří na h3).
6. **Přednáškou to nekončí** – „Další materiály pro školy (PDF)" (po přednášce, s fakturou, jen školy) + 30 dílů TV seriálu Hacknutá čeština na Streamu.
7. **Časté otázky** – 4× FAQ (rezervace, co si připravit, storno, faktura).
8. **Kdo jsem** – bio: foto (`assets/martin-kavka.jpg`) + jméno + řádka credentials s odkazy + věta o médiích (odkazy na ČT, ČRo, DVTV, Respekt).
9. **CTA panel** (zelený) – závěrečný nudge, tlačítko skroluje na `#kalkulacka` (ne mailto).
10. **Sticky CTA** (jen mobil) – skok na kalkulačku.

### Kalkulačka – UX detaily

- Tři inputy: počet tříd (slider 1–**4** + plus/minus tlačítka), žáků na třídu (number, default 25, max 30), vzdálenost z Prahy (number, **default prázdný**, placeholder *„např. 35 km"*).
- Když je vzdálenost prázdná: breakdown ukazuje *„Cestovné: – zadejte vzdálenost"*, celkem *„(bez cestovného)"*, na žáka *„–"*; mailto se přizpůsobí.
- Pod „Celkem bez DPH" je menším šedým písmem cena s DPH (`VAT_RATE = 0.21`).
- CTA tlačítko **„Objednat"** otevře předvyplněný `mailto:` (subject *„Objednávka přednášky o češtině"*, body se shrnutím z kalkulačky + prázdná pole Škola / Fakturační adresa / IČO / Kontaktní osoba / Termín / Téma). Pod tlačítkem je vysvětlivka, co se po kliknutí stane – ne „napište mi" fallback.
- **`box-sizing: border-box`** patří na `<input type=number>` i na full-width tlačítka – téma dává border-box jen `type=text/email/...`, takže bez něj pole/tlačítka přetékají vpravo.

### Heads-up checklist (otevřené úkoly)

- [ ] **Pracovní materiál PDF** – copy ho slibuje („Další materiály pro školy"), je potřeba ho jednou vytvořit (pak použitelný pro všechny školy).
- [ ] **Schema markup** (FAQPage, Person, Service) – doplnit těsně před launchem.
- [x] **Cílový hosting** – subdoména `prednasky.cestina20.cz`; `noindex` sundán 29. 9. 2026.
- [ ] **Reference / testimonialy** – sbírat od prvních objednávek; zatím sociální důkaz nepřidávat.

### Co se na stránce záměrně nedělá

- **Money-back guarantee**, **fake scarcity** („zbývají 3 termíny") i **pravidelné follow-up e-maily** – Martin to nechce, učitelé mají na marketingový BS detektor.

## Product: Report Jak mluví Česko (`/report`)

Landing page placeného reportu o nových slovech, slangu a trendech v češtině (kvartální a měsíční vydání, píše Martin). Poběží na **`report.cestina20.cz`** (Apache hosting mimo GitHub Pages, nahrává Martin ručně jako přednášky), proto je v `_config.yml` exclude listu. Krátká doména `jakmluvicesko.cz` na subdoménu jen přesměrovává (301). Page-specific CSS prefix: `jmc-`.

**Stránku tady ručně neupravuj – je generovaná.** Předloha žije v privátním repu `cestina20-interni` (`report/vzor/podstranka.html`) a stránka se z ní vyrábí příkazem `python3 nastroje/podstranka_web.py`, spuštěným ve složce `report/` privátního repa. Nástroj přepíše `report/index.html`, `robots.txt`, `sitemap.xml` a obrázky v `report/assets/` v tomhle repu, takže ruční zásah by další běh smazal. Úpravy textu, vzhledu i ceníku se dělají v předloze; zadání, rozhodnutí a otevřené body jsou tamtéž v `report/BRIEF.md`. Důvod oddělení: předloha nese interní poznámky a schované bloky, které do veřejného zdrojáku nepatří (nástroj z výstupu odstraňuje všechny HTML komentáře a `noindex`).

- **Kontaktní e-mail je `jsem@martinkavka.cz`** – report prodává Martin osobně, stejně jako přednášky.
- **Názvosloví:** stránka se jmenuje „Report Jak mluví Česko“; ve veřejných textech „ukázkové vydání“, ne „číslo 0“.
- **Ukázkové vydání se žádá e-mailem:** formulář (jméno, e-mail, obor, souhlas) nic neukládá, po odeslání otevře e-mail s vyplněnými údaji na `jsem@martinkavka.cz`; pod tlačítkem je adresa viditelně. Žádný formulář ani Kit (Martin 29. 11. 2026: na start co nejjednodušší); vydání posílá Martin ručně.
- **Objednávka tarifů** jde předvyplněným `mailto:` jako u přednášek, žádný košík ani platební brána.
- **Výpis vydání (`#archiv`)** je jediné místo, které se mění s každým kvartálním vydáním.
- **Hlavička** kopíruje navigaci živého webu (menu „Více“). Když se menu ve WordPressu změní, upraví se v předloze a stránka se vygeneruje znovu.
- Na nasazení se nahrává **jen složka `report/`**, nic dalšího z repa.

## Tool: Newsletter signup widget (`/prihlaseni-newsletter`)

Vlastní formulář pro přihlášení k Substack newsletteru „Slovo dne z Češtiny 2.0", náhrada za originální Substack iframe. Cílem je sjednocený vzhled s webem cestina20.cz a lepší konverze.

`prihlaseni-newsletter/index.html` slouží jako demo + zdroj embed snippetu pro WordPress. Nasazení řeší programátor Martina (vloží snippet jako blok „Vlastní HTML"). Adresář je v `_config.yml` exclude listu, takže se na github.io nepublikuje.

### Architektura

- **Dvě varianty:** `.nl-card` (kompaktní – sidebar, ~320 px, vše vystředěné, button na plnou šířku) a `.nl-card--inline` (široká – obsahový blok, logo + headline + popis vedle sebe, bullets v řadě, vstup + tlačítko v řadě). Stejný HTML, jediný modifikátor přepíná layout.
- **Logo:** `prihlaseni-newsletter/assets/logo-cestina20.png` (žlutá hvězda, 222×192 px, ~7 KB), 120 px v sidebaru, 96 px v inline. **Ne** themový `logo-new.svg`. Demo používá lokální relativní cestu. **Embed snippet (`<template id="nlSnippet">`) má logo inline jako base64 data URI** (~10 KB), aby byl samonosný.
- **Bullets jako `<div>`, ne `<ul>/<li>`:** vyhne se theme custom bulletům (viz Visual style rules). `.nl-card__list-item::before` = vlastní zelený kruh s bílou fajfkou (SVG data-URI).
- **Tlačítko vs theme defaulty:** snippet defenzivně přebíjí theme `button` rules (`text-transform: none; box-shadow: none; margin: 0`) + explicitní `height: 48px; padding: 0 16px`. Bez těchto override bude tlačítko UPPERCASE a vyšší než input.
- **Input + button výška:** oba `height: 48px`. V inline variantě má `.nl-card__row` `align-items: center`.

### Substack endpoint

POST na `https://cestina20.substack.com/api/v1/free` – stejný endpoint, který Substack iframe volá interně. Při CORS / non-2xx fallback `window.location` na `https://cestina20.substack.com/subscribe?email=…` – Substackem hostovaná stránka má e-mail předvyplněný. Double opt-in drží Substack.

### Copy a tonalita

- Headline: **„Buďte o slovo napřed"**
- Lead: „Každý všední den jedno vybrané slovo z Češtiny 2.0, se kterým zaperlíte před rodinou, přáteli i kolegy."
- Intro nad bullets: **„Co dostanete:"** Bullets: Slovo dne / Definice / Příklad použití.
- Sociální důkaz: **„Odebírá už přes 1 500 lidí"** (3. os. j. č., ne plurál „nás" – Čeština 2.0 je solopodnik).
- CTA: **„Odebírat"**. Placeholder: **„Zadejte svůj e-mail"**.
- Podpis: **„Posílá Martin Kavka, zakladatel slovníku Čeština 2.0"**.
- **Bez „Zdarma"** a **bez „Bez spamu / odhlášení kdykoli"** mikrokopie.

## Contacts & branding

- **`ja@cestina20.cz`** – veřejná adresa Čeština 2.0. Používej v kontaktních blocích a marketingových materiálech.
- **`kavka.martin@gmail.com`** – osobní git identity pro commity (autorství na GitHubu), **ne na veřejné materiály**. (Tenhle repo jede přes **GitHub Pages**, ne Vercel — e-mail s deployem nesouvisí.)
- **`info@hados.cz`** – kontakt pro PLK.
- **Kniha:** *Hacknutá čeština* (zmiňuj jako výstup projektu).
- **ČUNDR** je finální český překlad modelu FUDGE (Frequency, Unobtrusiveness, Diversity, Generation of forms, Endurance). Starší zkratka ČPOTR – nepoužívat.

## Typografické konvence (marketing copy Čeština 2.0)

- **České uvozovky `„…"`** (U+201E + U+201C), ne `"…"` ani `"…"`.
- **En-dash `–`**, nikdy em-dash `—`.
- **`&nbsp;`** po jednohláskových předložkách a spojkách (a, i, k, o, s, u, v, z) a u čísel s jednotkami (`13&nbsp;%`).
- **Bez teček za nadpisy.**

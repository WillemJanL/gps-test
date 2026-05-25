# GPS Test

Single-file PWA voor het testen van GPS-gedrag op **Android Chrome**. Bedoeld om vragen te beantwoorden als: *blijft `watchPosition` met `enableHighAccuracy` updates leveren als het scherm uit gaat, als de app in de achtergrond zit, of als de telefoon in mijn broekzak ligt?*

## Wat het doet

- Live `navigator.geolocation.watchPosition({ enableHighAccuracy: true, maximumAge: 0, timeout: 5000 })`.
- Tabel met de laatste 200 readings (nieuwste boven). Volledige log wordt apart bijgehouden voor export.
- Gap-detectie: rijen waar Δ > 5s rood gemarkeerd.
- Live teller van het aantal updates in de afgelopen 60 seconden.
- Screen Wake Lock toggle, met automatische re-request bij `visibilitychange` → `visible`.
- JSON-export met sessie-metadata, alle readings, en samenvattingstats (max gap, p95 accuracy, …).
- Auto-save naar `localStorage` zodat een per-ongeluk-swipe-close je sessie niet wist. Knop **Clear log (new session)** start expliciet een nieuwe sessie.
- PWA-installable (manifest + minimale service worker).

## Files

| File | Doel |
| --- | --- |
| `index.html` | Hele app: UI, CSS, JS — geen build step. |
| `manifest.json` | PWA-manifest (standalone, portrait, theme-color slate-900). |
| `icon-256.png` | 256×256 icoon. |
| `sw.js` | Minimale service worker — `skipWaiting` + `clients.claim`, geen caching. |
| `vercel.json` | `Cache-Control: no-store` op alle paths, zodat dev-iteraties direct doorkomen. |
| `README.md` | Dit document. |

## Lokaal draaien

Geolocation en service workers vereisen een secure context. `localhost` telt als secure, dus elke statische server volstaat:

```powershell
# Optie 1: Python
python -m http.server 8000

# Optie 2: Node
npx serve .
```

Daarna `http://localhost:8000`. Voor *Android-test op een echte telefoon* moet je via HTTPS — zie deploy.

## Deploy naar Vercel

```powershell
npm i -g vercel
vercel              # eerste keer: project linken
vercel --prod       # publish
```

Of via dashboard: nieuwe Vercel-project → import deze repo (of drag-and-drop de directory in vercel.com → Add New → Project). Geen build settings nodig; Vercel detecteert het als static.

Vercel geeft je een HTTPS-URL (bv. `https://gps-test-xxx.vercel.app`). Open die op je Android-telefoon in Chrome.

## Installeren als PWA op Android Chrome

1. Open de URL in **Chrome** op Android.
2. Menu (⋮) → **App installeren** (of "Aan startscherm toevoegen", afhankelijk van Chrome-versie).
3. App verschijnt op het startscherm en opent in `display: standalone` (zonder browser-chrome).

Chrome geeft ook automatisch een install-prompt na een paar seconden interactie. De PWA werkt prima zonder installeren, maar `display-mode: standalone` is interessant om te testen omdat Android het iets anders behandelt qua background throttling.

## Gebruik

1. Open de app, vul het **Scenario-label** in (bv. `B: scherm aan + wandelen`).
2. **Start tracking** → de teller en tabel beginnen te lopen.
3. Optioneel **Toggle wake-lock** als je het scherm aan wilt houden zonder timeout.
4. Voer het scenario uit (zie testprotocol hieronder).
5. Druk **Stop**, dan **Export JSON**. File komt in je Downloads als `gps-test-<scenario>-<datum>.json`.
6. Voor een nieuw scenario: **Clear log (new session)** → nieuwe label invullen → opnieuw starten.

## Testprotocol (Android)

Verwachting vooraf: alle vier scenario's leveren redelijk continue updates op Android Chrome. Doel is meten of dat klopt en hoe groot de gaps zijn.

Per scenario: ~10 minuten meten, daarna exporteren. Vergelijk de samenvattingen.

### Scenario A — scherm aan, stilstaand
- Telefoon op tafel, scherm aan, app op voorgrond.
- Wake-lock: aan (zodat het scherm niet uitvalt door inactiviteit).
- Doel: baseline. Wat is de update-frequentie en accuracy onder ideale omstandigheden?

### Scenario B — scherm aan, wandelen
- App op voorgrond, scherm aan, wake-lock aan.
- Wandel een bekende route (bv. rondje van ~500m).
- Doel: verifiëren dat coördinaten daadwerkelijk meebewegen en accuracy stabiel blijft tijdens beweging.

### Scenario C — in broekzak, 10 minuten
- Wake-lock aan, scherm mag uit door je broekzak, app op voorgrond (laatste actie vóór wegstoppen).
- Loop of fiets 10 minuten.
- Doel: blijven updates komen als de telefoon "in use" is maar het scherm fysiek bedekt is? Hoe vaak >5s gap?

### Scenario D — andere app op voorgrond
- Start tracking, schakel daarna naar een andere app (bv. Spotify, browser-tab).
- Wandel 10 minuten.
- Doel: hoe agressief throttled Android Chrome `watchPosition` als de tab niet zichtbaar is? (Verwachting: het werkt, maar updates kunnen vertragen.)

### Wat je in de export aantreft

- `session.scenarioLabel`, `session.displayMode` (standalone vs. browser), `session.wakeLockUsed`.
- `readings[]` met o.a. `accuracy`, `speed`, `heading`, en `deltaSecondsSincePrevious`.
- `summary` met `maxGapSeconds`, `gapsOver5sCount`, `updatesPerMinute`, `accuracyStats` (min/max/median/p95).

Vergelijk vooral `gapsOver5sCount` en `updatesPerMinute` tussen scenario's.

## TODO — later op iPhone testen

Deze PWA is voor Android gebouwd; iOS Safari heeft een paar bekende afwijkingen die nog moeten worden geverifieerd:

- **PWA-installatie**: iOS Safari heeft geen install-prompt; je moet via Share → "Add to Home Screen". Eenmaal geïnstalleerd draait het in een eigen webview, niet Safari.
- **Wake Lock API**: vanaf iOS 16.4 ondersteund. Op oudere iOS-versies faalt `navigator.wakeLock.request` en valt de status terug op "off" met een error.
- **Background geolocation**: iOS Safari pauzeert `watchPosition` zeer agressief zodra de tab niet zichtbaar is — verwachting is dat scenario C (broekzak) en D (andere app) op iOS bijna geen updates leveren.
- **PNG-icon**: rendert prima op iOS, maar transparante achtergrond rond het icoon zou hier nog gepolijst kunnen worden.

Wanneer een iPhone beschikbaar is: zelfde vier scenario's draaien, exports vergelijken met de Android-baseline.

## Bekende beperkingen

- `localStorage` heeft een limiet (~5 MB). Bij zeer lange sessies (>~30k readings) kan opslaan falen; de app toont dat dan als "laatste error". Export en dan **Clear log**.
- Service worker doet expres geen caching — dit is een dev-tool, geen offline-app. Combineer met `vercel.json` no-store headers zodat code-wijzigingen direct doorkomen.

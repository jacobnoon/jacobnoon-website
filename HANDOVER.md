# HANDOVER · jacobnoon.com

**Stand:** 11. Dezember 2026
**Zweck:** Übergabe zwischen Geräten und Claude-Sessions. Auf einem neuen PC oder in einer frischen Claude-Konversation diese Datei zu lesen geben, dann ist der Kontext sofort da.

---

## 1 · Projekt-Überblick

Eine **statische HTML/CSS/JS-Webseite** für Jacob Noon (Trainer, Coach, Mediator, Berlin). Zweisprachig DE/EN. Arbeitskopie: dieser OneDrive-Ordner (`Webseite - jacobnoon.com - laptop`).

**Status: Live unter jacobnoon.com. Hosting Netlify, Quellcode auf GitHub.**

---

## 2 · Hosting & Deployment (Stand November 2026)

### Die eine Regel

**GitHub ist die Wahrheit.** Was im Repository `jacobnoon-website` liegt, ist die Webseite. Der OneDrive-Ordner ist nur die Arbeitskopie. Am 3. November 2026 wurde der OneDrive-Ordner einmal komplett auf den GitHub-Stand gezogen, seitdem stimmen beide überein. Damit das so bleibt: jede Änderung erst lokal im OneDrive-Ordner machen, dann sofort hochladen.

### Workflow: Branch, Vorschau, ein Merge (Standard seit 11.12.2026)

Jeder Commit auf `main` ist ein Production Deploy bei Netlify und kostet 15 Credits (Free-Plan: 300 Credits im Monat, also rund 20 Deploys). Vorschauen sind kostenlos. Deshalb geht nichts mehr direkt auf `main`.

1. Datei im OneDrive-Ordner ändern (Claude macht das per Shell).
2. Arbeits-Branch auf GitHub anlegen, falls keiner offen ist (Branch-Auswahl oben links, Namen eintippen, „Create branch ... from main"). Bisher hieß er `redesign`.
3. Upload-Seite des **Zielordners im Branch** öffnen:
   - Hauptebene (`styles.css`, `components.js`, `sitemap.xml`, `_redirects`): https://github.com/jacobnoon/jacobnoon-website/upload/BRANCH
   - Unterordner: gleicher Link plus Pfad, z. B. `.../upload/BRANCH/vita` oder `.../upload/BRANCH/en/about`
4. Datei hochladen, Commit-Nachricht setzen, „Commit changes". Pro Ordner ein eigener Upload, weil fast jede Seite `index.html` heißt.
5. Pull Request gegen `main` anlegen (`.../compare/main...BRANCH`). Netlify baut automatisch eine Vorschau: `https://deploy-preview-NUMMER--scintillating-parfait-b4a7fa.netlify.app/`. Jeder weitere Upload in den Branch aktualisiert sie.
6. Jacob prüft die Vorschau, auch am Handy. Erst nach seinem Ja: „Merge pull request". Das ist ein einziger Production Deploy, egal wie viele Dateien.

**Stolperfalle, die schon passiert ist:** Eine `index.html` aus einem Unterordner in den falschen Ordner hochgeladen überschreibt die Seite dort. Am 3.11.2026 landete so die About-Seite auf der Hauptebene und die Trainings-Seite unter `en/about` (repariert am 11.12.2026). Deshalb immer den Upload-Link des richtigen Zielordners öffnen. Die kleine `index.html` (ca. 2 KB) der Hauptebene ist die Weiterleitungsseite.

**Zweite Stolperfalle:** „Commit changes" geht manchmal still verloren, wenn die Datei noch hochlädt. Nach jedem Commit prüfen, ob er in der Commit-Liste steht (`git fetch origin` und `git log origin/BRANCH`).

GitHub Desktop wird nicht mehr genutzt. Die lokale Git-Konfiguration im Ordner (`.git`) dient Claude nur zum Vergleich mit GitHub (`git fetch`, `git diff origin/main`), nicht zum Pushen. Claude darf im Ordner nicht löschen, deshalb liegen in `.git` umbenannte Lock-Dateien (`stale-...`). Sie stören nicht und können weg.

### Vor jedem Upload: Abgleich

Bevor Claude eine Datei ändert, prüft es sie gegen GitHub (`git fetch origin` und `git diff origin/main -- <datei>`). Weicht die lokale Datei schon vorher ab, zuerst die GitHub-Version übernehmen, dann ändern. Sonst werden fremde Änderungen überschrieben.

### Netlify
- **Site-Name:** `scintillating-parfait-b4a7fa`
- **Test-URL:** `https://scintillating-parfait-b4a7fa.netlify.app/`
- **Domain:** `jacobnoon.com` (live, DNS bei Namecheap)
- **Plan:** Free
- **Auto-Deploy** bei jedem Commit auf `main` (15 Credits je Deploy). **Deploy Previews** für Pull Requests sind aktiv und kostenlos

### GitHub
- **Repository:** https://github.com/jacobnoon/jacobnoon-website (Branch `main`)

---

## 3 · Domain & DNS

Domain `jacobnoon.com` liegt bei **Namecheap** (Transfer von Jimdo im Mai 2026). DNS zeigt auf Netlify.
- Microsoft 365 MX-Record: Host `@`, Typ MX, Wert `jacobnoon-com.mail.protection.outlook.com`, Priorität 1.
- Falls Mail oder Domain je haken: Namecheap → `jacobnoon.com` → Advanced DNS.

---

## 4 · Routing & Sprachen

Sprachweiche in `_redirects` (Netlify-Edge): Besucher aus DE/AT/CH oder mit deutscher Browsersprache landen auf `/de/`, alle anderen auf `/en/`. Die Datei `/index.html` ist eine Fallback-Weiterleitungsseite (Meta-Refresh und JS), sie wird nur ausgespielt, wenn die Edge-Regel nicht greift.

| URL | Inhalt | lang |
|---|---|---|
| `/` | Weiterleitung nach Land/Sprache | |
| `/de/` | Deutsche Startseite | de |
| `/en/` | Englische Startseite | en |
| `/trainings/` plus fünf Unterseiten (`konfliktmanagement`, `verhandlung`, `fuehrungskommunikation`, `moderation`, `praesentationstraining`), `/coaching/`, `/vita/`, `/schnabeltrifftohr/`, `/scheiterheiter/`, `/konflikt-check/`, `/needy-podcast/`, `/impressum/`, `/datenschutz/`, `/agb/`, `/widerruf/`, `/stornierung/` | Deutsche Unterseiten (top-level, **nicht** unter `/de/`) | de |
| `/en/trainings/` (+ `conflict-management`), `/en/coaching/`, `/en/about/`, `/en/schnabeltrifftohr/`, `/en/scheiterheiter/`, `/en/conflict-check/`, `/en/needy-podcast/`, `/en/imprint/`, `/en/privacy/`, `/en/terms/`, `/en/cancellation/`, `/en/cancellation-policy/` | Englische Unterseiten | en |

**Warum DE-Unterseiten nicht unter `/de/`?** QR-Codes auf gedruckten Schnabel-trifft-Ohr-Karten zeigen auf `jacobnoon.com/schnabeltrifftohr/{figur}/`, die müssen weiter funktionieren.

`components.js` baut Navigation, Footer und den Sprachumschalter dynamisch. Neue Seiten brauchen dort einen Eintrag in `getOtherLangUrl()`, sonst springt der Sprachwechsel auf die Startseite.

---

## 5 · Aktive externe Dienste & Konten

### Stripe
- **Account:** Jacobnoon (`acct_1PSz4I08BN2LT5CT`)
- **Produkt:** „Schnabel Trifft Ohr - Das Kartenspiel" (`prod_UWco8PRxdsoreg`)
- **Aktiver Preis:** 34,99 € inkl. MwSt (Standardpreis `price_1UEU4c08BN2LT5CT8EXXx0L1`, seit 11.09.2026; alter Preis 23,99 € `price_1TXZYz08BN2LT5CTWsInRm1Q`)
- **Payment Link:** `https://buy.stripe.com/3cI3cnaj57ZubOPbmg3F600`
- **Versandtarife:** Deutschland 4,90 €, EU 9,99 €
- **MCP-Connector:** verbunden, Read-Only

### Calendly
- **Virtual Coffee:** `https://calendly.com/jacobnoon/virtual-coffee`
- Eingebaut als CTA auf: EN+DE Landing-Hero, EN+DE Kontakt-Sektion, Vita/About-Sidebar, EN+DE Coaching-Schlusstext

### E-Mail
- Alle `mailto:` auf der Seite → `mail@jacobnoon.com`
- **Provider:** Microsoft 365

### LinkedIn (im Footer)
`https://www.linkedin.com/in/jacob-noon/`

---

## 6 · Datei-Inventur (Stand November 2026)

- 54 `index.html`-Dateien (DE- und EN-Seiten, 16 Schnabel-trifft-Ohr-Figurenseiten, Danke-Seiten, Downloads)
- `404.html` Fehlerseite
- `konflikt-check/app.html` und `app.html`: die Konflikt-Check-App (Eidenschink-Leitunterscheidungen), eingebettet per iframe in `/konflikt-check/` und `/en/conflict-check/`
- `vita/zertifikate/` mit fünf Zertifikats-PDFs
- `downloads/` (Design-Thinking-Handout und Fotoprotokoll), `danke-schnabeltrifftohr/dateien/` (Kartenset, Beobachtungsbogen, Workshopplan)

**Wichtige Dateien im Root:**
- `styles.css` globale Styles inkl. Mobile-Overrides
- `components.js` Nav, Footer, Sprachumschalter
- `_redirects` Jimdo-Migrations-301er und Sprachweiche
- `_headers` Security-Header für Netlify
- `sitemap.xml`, `robots.txt`
- `logo.svg`, `logo-white.svg`, `favicon.png`, `apple-touch-icon.png`, `og-image.jpg`
- `Profilfoto23.jpg`, `Profilfoto23-cutout.png`, `training-action.jpg`

Nicht Teil der Webseite, liegen aber im Ordner: `FIX-CONFIG.bat`, `GITHUB-REPARATUR.ps1` (alte Reparaturskripte aus der GitHub-Desktop-Zeit, können weg), die `*.backup-*`-Dateien, ein Kindle-Notizbuch, Design-Dokumente und Fotos.

---

## 7 · Geschäftsdaten (Impressum/AGB)

- Jacob Noon – Noon Coaching
- **Adresse:** Charlottenburger Straße 138, 13086 Berlin (bestätigt 3.11.2026)
- **Telefon:** +49 176 82237530
- **E-Mail:** mail@jacobnoon.com
- **USt-IdNr.:** DE319209378
- **Finanzamt:** Pankow/Weißensee

---

## 8 · Offene To-Dos

### Jetzt
- [ ] SEO: einen Text bauen, der auf `/trainings/konfliktmanagement/` einzahlt (Position 44 trotz 774 Impressionen)
- [ ] Restliche Fotos einbauen und nach der Bearbeitung alle Vorschauen tauschen; Hero und Vita mit neuem Porträt
- [ ] Die zehn `*.backup-*`-Dateien auch auf GitHub löschen (lokal sind sie weg)

### Shop
- [ ] **VerpackG-Registrierung** bei ZSVR (lucid.verpackungsregister.org), Pflicht für B2C-Versand
- [ ] AGB und Widerrufsbelehrung anwaltlich gegenchecken lassen
- [ ] Stripe-Test-Bestellung durchführen und refunden

### Inhaltlich
- [ ] Englische Print-Version des Kartenspiels (Hinweis-Banner auf `/en/schnabeltrifftohr/` ist integriert)
- [ ] Produktfoto vom Spiel in `schnabeltrifftohr/img/produkt.jpg` ablegen
- [ ] Needy Podcast wieder einblenden, sobald es neue Folgen gibt (siehe Abschnitt 9)

### Optional
- [ ] Stripe MCP Connector mit Write-Scopes neu verbinden

---

## 9 · Inhaltliche Änderungen

### Dezember 2026 (11.12.)
- ✅ **Fehler behoben:** `/en/about/` zeigte seit 3.11. die Trainings-Seite, auf der Hauptebene lag die About-Seite. Beide wiederhergestellt.
- ✅ **Redesign nach dem Design System „Jacob Noon"** (Claude-Artefakt https://claude.ai/artifact/Tn9FB7v514b9UQVGFSPSgs, dort zuerst `project/README.md` lesen). Stufe 1 und 2 live über Pull Request #1:
  - `styles.css`: Tokens, Bühne im Hero (Licht von oben), Marker (`.jn-marker`, schief im Hero, `--flach` auf Weiß, `--gemischt` für Groß- und Kleinschreibung), Claim (`.jn-claim`), Sprechblase für Kundenstimmen (`.testimonial`), Buttons Anthrazit auf Grün, Labels grau statt grün, kein farbiger Rand links, Karten heben sich beim Hover.
  - Startseite DE: „KONFLIKT IST KEIN BUG, SONDERN [EIN FEATURE.]", „sondern" bewusst weiß außerhalb des Markers. Startseite EN: „[IT'S A FEATURE.]" komplett im Marker (Jacobs Entscheidung).
  - EN: „One goal: agency." statt „capability."
- ✅ **Stufe 3** (live über Pull Request #2): schiefer Marker in den Heroes der Unterseiten, flacher Marker in je einem Abschnittstitel, grüne Wörter auf Weiß entfernt, Ränder links durch Linie oben ersetzt. Hero der Startseiten mobil (Jacobs Entscheidung): oben ein weißes Feld mit Label und Foto, der Oberkörper endet genau an der Kante zur dunklen Bühne, darunter der Claim. Die Desktop-Version bleibt, wie sie ist.
- ✅ **Texte** (Pull Request #3): 268 Gedankenstriche auf 37 Seiten ersetzt (Komma, nach fettem Begriff Doppelpunkt, vor neuem Hauptsatz Punkt; Liste in `2026-12-11_jacobnoon_Gedankenstriche-vorher-nachher.md`). Trainings-Hero heißt jetzt „Trainings, die knistern." Meta-Descriptions für die 16 Schnabel-Figurenseiten.
- ✅ **Abschnitt Online-Trainings** auf `/trainings/#online` und `/en/trainings/#online`: Jacobs Studio-Geschichte (Pandemie, Teleprompter für Blickkontakt, Kamera an, Selbstwirksamkeit).
- ✅ **Neue Fotos** (Shooting Jenny Penas, 9.12.2026, nur aus Jacobs Auswahl von 15, Ordner `Claude-Ordner/2026-12-09_Portrait-Fotos_Jenny-Penas/01_Alle-Vorschauen/02_Meine-Auswahl-15`): `foto-online-studio.jpg` (Nr. 1, Titelfolien auf die grünen Screens montiert), `foto-coaching.jpg` (Nr. 17), `foto-mediation.jpg` (Nr. 43), `foto-flipchart-feed.jpg` (Nr. 7), `foto-404.jpg` (Nr. 52). Alle schwarzweiß, die Folien bleiben farbig. Die Fotos sind unbearbeitete Vorschauen und werden gegen die bearbeiteten Fassungen getauscht. Noch nicht verwendet: Nr. 4, 11, 24, 26, 27, 32, 36, 37, 40, 58. Die KI-Porträts (Aragon) kommen nicht auf die Seite.
- **Search Console** (drei Monate bis 9.12.2026): 158 Klicks, 2.730 Impressionen (Juli: 53 und 828). Stärkste Seite `/schnabeltrifftohr/` (65 Klicks, 1.069 Impressionen). `/trainings/konfliktmanagement/` hat 774 Impressionen auf Position 44, dort fehlen Inhalte und Links von außen. Blog-Block und EN-Zwillinge sind vorerst zurückgestellt.
- Regeln fürs Weiterbauen: ein schiefer Marker pro Ansicht, ein flacher pro Abschnitt, höchstens vier Wörter, Grün als Schrift nur auf Dunkel. Die Schnabel-trifft-Ohr-Seiten und die Konflikt-Check-App behalten ihr eigenes Erscheinungsbild.

### November 2026 (3.11.)
- ✅ **Schranner-Konzept** als achtes Modell unter „Modelle & Frameworks" (DE Vita + EN About), vor „Systemisches Führen". Raster jetzt 2 × 4.
- ✅ **EAT-Modell** aktualisiert: „Einfühlen → Akzeptieren → Transformieren" bzw. „Empathize → Accept → Transform". Die alte Fassung „Explore → Absorb → Transform" ist auf der Seite nirgends mehr.
- ✅ **Needy Podcast ausgeblendet:** Einträge in Nav-Dropdown „Sonstiges"/„Other" und im Footer in `components.js` auskommentiert, die beiden Sitemap-Einträge ebenfalls. Die Seiten `/needy-podcast/` und `/en/needy-podcast/` existieren weiter und sind per Direktlink erreichbar. Zum Wiedereinschalten: die vier Kommentare in `components.js` und den Kommentarblock in `sitemap.xml` entfernen.
- ✅ OneDrive-Ordner komplett auf GitHub-Stand gezogen; Workflow auf Browser-Upload umgestellt.

### September 2026
- ✅ Konflikt-Check-App (`/konflikt-check/`, `/en/conflict-check/`)
- ✅ Trainings-Unterseiten für die fünf Themen (DE) plus `conflict-management` (EN)
- ✅ Downloads und Danke-Seiten für Schnabel trifft Ohr, Preis auf 34,99 €

### Mai 2026
- ✅ Needy Podcast (DE) ins Deutsche übersetzt
- ✅ Systemisches Führungsverständnis eingebaut (DE + EN Vita/About: Säule-Kachel + Framework-Eintrag), ohne explizite Namensnennung
- ✅ Textlicher Feinschliff über alle DE-Seiten + EN-Sync (20. Mai 2026)
- ✅ Trainingsthemen neu strukturiert (20. Mai 2026). Rückgrat „Konflikt ist der Stoff, Dramaturgie das Handwerk". Fünf Themen mit Konflikt-Winkel-Tags:
  - 01 Konfliktmanagement · Konflikt direkt
  - 02 Schwierige Gespräche & Verhandlung · Konflikt am Tisch
  - 03 Führungskommunikation · Konflikt als Feature (Eidenschink: dysfunktional → funktional)
  - 04 Moderation · Konflikt in der Gruppe (Liberating Structures + Deep Democracy/Lewis-Methode; Jacob ist zertifiziert)
  - 05 Wirkungsvoll präsentieren · Konflikt als Motor (Storytelling)
  - Applied Improvisation steht separat als „Die Methode"
  - Moderation-Modul grenzt sich explizit von der Mediations-Dienstleistung auf /coaching/ ab

---

## 10 · Wichtige Designentscheidungen

- **Sprachweiche nach Land/Browsersprache**, EN als Fallback (strategisch wegen UK-Relocation 2027)
- **Statische Webseite:** schnell, günstig, wartungsarm
- **Shop über Stripe Payment Link:** geringe Komplexität
- **Profilfoto im Hero:** unten rechts, transparent freigestellt, B&W
- **Design-Konstanten:** Oswald (Headlines), DM Sans (Fließtext), Grün #4CC265 als Primärfarbe. Maßgeblich ist das Design System „Jacob Noon" (siehe Abschnitt 9, Dezember 2026)

---

## 11 · So machst du auf dem nächsten Gerät weiter

1. OneDrive synchronisieren lassen (Ordner `Webseite - jacobnoon.com - laptop` vollständig).
2. Den Ordner `Claude-Ordner` in Claude verbinden.
3. Diese `HANDOVER.md` lesen lassen: *„Lies HANDOVER.md im Webseiten-Ordner und sag mir, wo wir stehen."*
4. Claude prüft als Erstes `git fetch origin` + `git status`, ob OneDrive und GitHub noch übereinstimmen.
5. Änderungen: lokal per Claude, Upload in einen Branch, Vorschau, dann Merge (Abschnitt 2).

---

*Letzte Aktualisierung: 11. Dezember 2026*

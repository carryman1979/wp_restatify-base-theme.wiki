# Restatify Base Theme - Wiki (DE)

Stand: Version 1.0.1, getestet bis WordPress 6.9

Diese Seite ist als zentrale One-Page-Dokumentation für Installation, Entwicklung, Betrieb und Release des Themes gedacht.

## Inhaltsverzeichnis

- Zweck und Architektur
- Enthaltene Blöcke
- Schnellstart Installation
- Externe Installation (Release-ZIP)
- Entwicklung lokal
- Build und Assets
- Block-Hintergründe und Variablen
- Troubleshooting
- Release-Workflow
- Verlinkte Projektdokumente

---

## Zweck und Architektur

Restatify Base ist ein Custom-WordPress-Theme mit Fokus auf Gutenberg/Site-Editor und einer eigenen Section-basierten Blockbibliothek.

Technische Eckpunkte:

- Blockbasierte Architektur über `/src` (Quellen) und `/build` (kompilierte Assets)
- Automatische Block-Registrierung über `inc/blocks.php`
- Einheitliche Background/Layout-Steuerung über Shared-Controls
- Theme-kompatible CSS-Variablen für Light/Dark und Sektionen

---

## Enthaltene Blöcke

Das Theme enthält aktuell:

- Hero
- Services
- Studies
- Testimonials
- Mission
- Metrics
- Insight
- Gallery
- FAQ
- Pricing
- Contact
- Clients

---

## Schnellstart Installation

### Option A: Theme manuell installieren

1. Theme als ZIP in WordPress hochladen
2. Aktivieren unter Design > Themes
3. Site-Editor öffnen und Restatify-Blöcke einsetzen

### Option B: Theme-Ordner kopieren

1. Theme in wp_restatify-base-theme kopieren
2. Aktivieren
3. Site-Editor verwenden

---

## Externe Installation (Release-ZIP)

Für externe Installationen bitte ein Release-ZIP mit kompilierten Assets verwenden.

### ZIP erzeugen

1. Im Theme-Ordner:
   - `npm install`
2. Paket bauen:
   - `npm run package`
3. Ergebnis liegt in:
   - `/release/wp_restatify-base-theme-<version>.zip`

Hinweis:
- Für dieses Theme nicht auf ein reines Source-ZIP verlassen, da für Gutenberg die kompilierten `/build`-Assets benötigt werden.

---

## Entwicklung lokal

1. Abhängigkeiten installieren:
   - `npm install`
2. Entwicklung mit Watch:
   - `npm run start`
3. Produktionsbuild:
   - `npm run build`
4. Paket für Deployment:
   - `npm run package`

---

## Build und Assets

Struktur:

- `/src` enthält Block-Quellcode (JS/CSS/block.json)
- `/build` enthält kompilierte, deploybare Assets
- `/inc/blocks.php` registriert Blöcke aus dem Build-Verzeichnis

Wichtig:
- Ohne gültigen Build können Blöcke in externer Installation nicht korrekt geladen werden.

---

## Block-Hintergründe und Variablen

Das Theme injiziert Default-Hintergrundvariablen für Blöcke zur Laufzeit.

Relevant:

- Registrierung und Variablen-Handling in `inc/blocks.php`
- Theme-Token in style.css (z. B. Farben und Oberflächen)
- Shared Background/Layout-Logik in `src/shared/*`

Empfehlung:
- Für neue Blöcke denselben Variablen- und Naming-Standard beibehalten.

---

## Troubleshooting

### Blöcke erscheinen nicht im Editor

Prüfen:

- Theme aktiv?
- Build vorhanden (`/build/*/block.json`)?
- Nach Änderungen `npm run build` ausgeführt?

### Styles fehlen im Frontend

Prüfen:

- Kompilierte Assets in `/build` aktuell?
- Block korrekt registriert in `inc/blocks.php`?

### Hintergrundbild/Overlay verhält sich unerwartet

Prüfen:

- Block-Attribute für Background/Overlay gesetzt?
- CSS-Variablen in Theme-Styles verfügbar?
- Theme-Modus (light/dark) korrekt gesetzt?

### Externe Installation zeigt Fehler

Prüfen:

- Wurde ein Release-ZIP aus `npm run package` verwendet?
- Nicht versehentlich Source-ZIP ohne Build genutzt?

---

## Release-Workflow

1. Versionen aktualisieren:
   - style.css
   - package.json
   - readme.txt
   - optional README.de.md
2. Changelog pflegen
3. Produktionsbuild validieren:
   - `npm run build`
4. Release-ZIP erzeugen:
   - `npm run package`
5. Smoke-Test in externer WP-Testinstanz
6. Commit + Tag + Push
7. GitHub Release Notes ergänzen

---

## Verlinkte Projektdokumente

- EN Readme
- DE Readme
- Release-Tags in GitHub
- Packaging-Skript:
  - `scripts/create-release-zip.ps1`

Wenn du willst, mache ich dir daraus noch eine zweite, kürzere Public-Wiki-Version (max. 120 Zeilen) für Endnutzer und behalte diese hier als interne Team-Doku.
# Build-Abhaengigkeiten: Haertung vom 2026-11-04

[PR #46](https://github.com/carryman1979/wp_restatify-base-theme/pull/46)
ist nach erfolgreicher PHP-/JS-/Build-CI und GitGuardian-Pruefung gemergt.
Theme-Version bleibt **1.2.2**; kein Release und kein Deployment.

## Kompatibel behoben

- `body-parser` **1.20.5 -> 1.20.9**, innerhalb von Express `~1.20.5`:
  GHSA-27r3-jxmh-p828 (high) und GHSA-v422-hmwv-36x6 (low).
- `zod` **4.6.5 -> 4.6.7**, innerhalb der Bereiche von React Hooks und
  Chromium Bidi: GHSA-mrhx-c7xc-m3w5 (high).
- Keine neuen Overrides. Doppelten `serialize-javascript`-Schluessel
  entfernt; der wirksame Bereich `^7.1.3` bleibt erhalten.

Registry: `https://registry.npmjs.org/`.
`npm audit`: **38 -> 36** betroffene Pakete, **2 high -> 0 high**,
verbleibend **33 moderate / 3 low**, **0 critical**.
Das sind einschliesslich abhaengiger Metavulnerabilities nicht 36 einzelne
Sicherheitsluecken. `npm audit --omit=dev`: **0**.

## Bewusst offen, nicht unterdrueckt

- **Minimatch, Dependabot #193, medium:** Patch ab 11.0.1. Version 11
  entfernt `makeRe`/`matchOne` und ersetzt RegExp in `Minimatch.set` durch
  Matcher. Glob 10 unter `test-exclude` erwartet dort noch RegExp.
  Ein pauschaler Major-Override ist nicht API-kompatibel.
- **Glob, moderate:** GHSA-3g3m-2fjr-6pw4 betrifft die installierten
  Versionen 10.5.0 und 13.0.6. Patch ab 14.0.2, mit Minimatch 11 und
  Path-Scurry 3; Jest und `test-exclude` verlangen noch die alten Majors.
- **Deepmerge, Dependabot #191, low:** Registry weiterhin 4.3.1, kein
  gepatchtes Upstream-Release. Jest nutzt CommonJS-Funktionsaufruf und
  `.all()`; Alternativen wie `deepmerge-ts` sind kein API-identischer
  Drop-in-Ersatz. Kein Alias, Downgrade oder Adapter nur zur Alert-Beseitigung.

`@wordpress/scripts` 37.1.0 bringt unter anderem Webpack-Dev-Server 6,
migriert jedoch nicht die direkt installierte Jest-/Glob-Kette.
36.1.0 bleibt erhalten. Weitere Bereinigung braucht eine gesondert
getestete Toolchain-Migration bzw. passende Upstream-Releases; fuer
Deepmerge einen Fix oder eine getestete Ersatzintegration in den Verbrauchern.
Ein rein lokaler Dev-Server reduziert die Netzwerk-Exposition, beseitigt
aber Risiken durch nicht vertrauenswuerdige Dateien/Configs nicht.

## Verifikation

Mit isoliertem Node **24.22.2**, ohne globale Runtime-Aenderung:

```bash
npm ci
npm run test:dependencies
npm run test:unit:js -- --runInBand
npm run package
```

- `npm ci`: zweimal erfolgreich, Lockfile unveraendert.
- Dependency-Suite: **13/13**, inklusive neuer Express-/Zod-Regressionen.
- JS: **9 Suites / 89 Tests**.
- PHP 8.3 / PHPUnit 10.5: **10 Tests / 77 Assertions**.
- Shared-Bootstrap: `packaged`, `local`, `mu` und extrahiertes ZIP erfolgreich.
- Kanonisches Packaging einschliesslich Produktionsbuild erfolgreich.
  ZIP nur lokal zur Validierung, keine neue Veroeffentlichung.
- HTTP-Smokes nur kurzzeitig auf `127.0.0.1`; Server werden beendet.

Die ausfuehrliche, mit dem Code versionierte Begruendung steht unter
[Build-Abhaengigkeiten pflegen](https://github.com/carryman1979/wp_restatify-base-theme/blob/main/wiki/Home.md#build-abhaengigkeiten-pflegen).

# Klartext Backplot Editor – Heidenhain

Heidenhain-Klartext-Backplot als Single-File-Web-App (`www/index.html`) mit Capacitor-Hülle für Android.

- Editor mit Syntax-Highlighting, Sprung über TOOL CALL / S-Drehzahlen, Q-Parameter-Markierung, Suchen, Umnummerieren
- Timeline mit Play, Satzschritt, Laufzeitschätzung, Editor ↔ Plot gekoppelt
- Radiuskorrektur RL/RR nach Heidenhain-Logik (Übergangskreis außen, Schnittpunkt innen, Konturverletzung)
- APPR/DEP, RND, CHF, Polar, Helix, LBL/CALL/REP, FN, Bohrzyklen 200–209/240, Muster 220/221, Zyklus 7/8/10/11
- three.js lokal in `www/lib` – läuft komplett offline

## APK

Jeder Push auf `main` baut per GitHub Actions eine Debug-APK.
Download: Releases → `latest` → `Klartext-Backplot.apk`.

Lokal: `npm install && npx cap add android && npm run apk`

## Lizenz

AGPL-3.0 – © Benny / O·C·E·A·N

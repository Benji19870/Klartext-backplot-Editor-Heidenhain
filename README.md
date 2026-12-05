# Klartext Backplot Editor – Heidenhain

**Heidenhain Klartext NC-Editor und Backplot/Simulator für TNC 530, iTNC 530, TNC 640, TNC 620 und TNC 7.**
Läuft komplett offline im Browser oder als Android-App – ohne Installation, ohne Konto, ohne Overhead.

*Heidenhain conversational (Klartext) CNC program editor and toolpath backplot / simulator for TNC 530, iTNC 530, TNC 640 and TNC 7 – with real tool radius compensation (RL/RR), cycles, timeline playback. Offline web app + Android APK.*

---

## Funktionen

**Editor**
- Syntax-Highlighting für Heidenhain Klartext (Achsen, Q-Parameter, RL/RR, F/S/M, Zyklen, Kommentare)
- Springen von TOOL CALL zu TOOL CALL und durch alle S-Drehzahlen
- Q-Parameter antippen → alle Vorkommen markiert, Wertverlauf aus der Simulation
- Suchen (F3), Gehe zu Satz, Satznummern neu vergeben
- Öffnen und Speichern von `.h`-Dateien (ISO-8859-1 / UTF-8)

**Backplot / Simulation**
- 3D-Ansicht (ISO, XY, XZ, YZ), Rohteil aus `BLK FORM`
- Timeline mit Play, Satz vor/zurück, Laufzeitschätzung aus F und FMAX
- Editor und Plot gekoppelt: Zeile antippen → Werkzeug springt dorthin, Bahn antippen → Zeile im Editor
- Eilgang, Vorschub, Zyklen, programmierte Kontur einzeln ein-/ausblendbar

**Radiuskorrektur RL / RR nach Heidenhain-Logik**
- An- und Abfahren senkrecht zum ersten / letzten Konturelement
- Außenecken mit Übergangskreis, Innenecken über Schnittpunkt der Äquidistanten
- Warnung bei Konturverletzung und wenn der Werkzeugradius größer ist als ein Innenradius

**Unterstützter Sprachumfang**
- `L`, `LP`, `C`, `CP` (inkl. Helix), `CR`, `CT`, `CC`, `RND`, `CHF`, inkrementell `IX/IY/IZ/IPA/IPR`
- `APPR` / `DEP` LT, LN, CT, LCT
- Q-Parameter, Formeln, `FN 0–13`, `FN 9–12 IF … GOTO LBL`, `LBL`, `CALL LBL`, `REP`
- Bohrzyklen 200–209, 240, Punktmuster 220 / 221, `M99`, `M89`, `CYCL CALL`, `CYCL CALL POS`
- Zyklus 7 (Nullpunkt), 8 (Spiegeln), 10 (Drehung), 11 (Maßfaktor), `TRANS DATUM`
- Taschenzyklen 251–257 werden als Umriss angezeigt

**Prüfungen – keine Überraschungen an der Maschine**
- Eilgang unterhalb der Rohteil-Oberkante
- Bahn unterhalb der Rohteil-Unterkante
- positive Tiefe Q201, fehlender Vorschub, RL↔RR ohne R0, fehlende Labels, Endlosschleifen

## Benutzen

- **Browser:** `www/index.html` öffnen – fertig. Funktioniert offline.
- **Android:** APK unter [Releases → latest](../../releases/tag/latest) herunterladen und installieren.

Werkzeugradien stehen nicht im NC-Programm. Sie werden im Reiter *Werkzeuge* pro T-Nummer eingetragen (Standard 5 mm, `DR` aus dem TOOL CALL wird addiert).

## Bauen

Jeder Push auf `main` baut per GitHub Actions eine Debug-APK.

Lokal (Node ≥ 24, Android SDK, JDK 21):

```bash
npm install
npx cap add android
npm run apk
```

## Hinweis

Der Backplot ist eine Prüfhilfe und ersetzt nicht die Grafik und Prüfung an der Steuerung.

## Lizenz

AGPL-3.0 – © Benny / O·C·E·A·N

---

<sub>Stichworte: Heidenhain, Klartext, Klartextprogrammierung, TNC 530, iTNC 530, TNC 640, TNC 620, TNC 7, TNC 426, NC-Editor, CNC-Editor, Backplot, Simulation, Fräsen, Radiuskorrektur, RL, RR, Zyklus 200, Zyklus 220, Q-Parameter, conversational programming, CNC simulator, toolpath viewer, NC viewer, milling.</sub>

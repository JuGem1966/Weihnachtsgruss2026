# Weihnachts- & Neujahrsgruss – Technische Kurzbeschreibung

Selbstlaufende Grusskarten-Seite (eine einzige HTML-Datei, keine Build-Tools, kein Framework) mit optionalem Tausch-Puzzle, Gruppen-Parametrisierung und Hintergrundmusik. Stand: Version 3.4 (14.12.2026).

## Aufrufprinzip

| Aufruf | Ergebnis |
|---|---|
| `Weihnachts-Neujahrsgruss.html` | Standard-Grusskarte: Kathedrale (Hero), Krippe mit Text «Frohe Weihnachten und einen guten Rutsch ins 2027!», **ohne Puzzle** |
| `…?gruppe=<token>` | Gruppen-Version mit Puzzle, Gruppentexten und Gruppenbildern (Tokens siehe Tabelle) |
| unbekanntes/kein Token | fällt auf die Standard-Ansicht zurück |

Die Aufruf-Tokens sind **absichtlich nicht sprechend**, damit Gruppen-Adressen nicht erratbar sind (Wer `gpk` kennt, dürfte sonst `viko` probieren). Alte sprechende Werte (`?gruppe=gpk` usw.) sind seit Version 3.4 ungültig und landen auf der Standard-Ansicht.

| Gruppe | Token | Ordner |
|---|---|---|
| GPK | `r7kxw9` | `bilder/gpk/` |
| Familie | `m3pq48` | `bilder/familie/` |
| Freunde | `t8vnb2` | `bilder/freunde/` |
| VIKO | `s6chld` | `bilder/viko/` |
| Männerliga | `w9fjz5` | `bilder/maennerliga/` |
| Freundeskreis | `q4dy8m` | `bilder/freundeskreis/` |

Die Tokens stehen zentral in `GROUP_TOKENS` im Skript-Block. **Wichtig:** Ein Token zu ändern macht alle verschickten Links der betroffenen Gruppe ungültig.

Zentrale Steuerung im Skript-Block der HTML-Datei:

- `GROUP_FOLDERS` – Mappt Gruppenkey (`gpk`, `familie`, …) auf den Ordner `bilder/<gruppe>/`. Gruppenkey und Ordnername bleiben sprechend (Pflege), nur der URL-Parameter ist unsprechend.
- `GROUP_TOKENS` – Mappt Gruppenkey aufs unsprechende Aufruf-Token.
- `getActiveGroup()` – liest `?gruppe=` per `URLSearchParams`, vergleicht mit `GROUP_TOKENS` (gross-/kleinschreibungsunabhängig); ohne oder bei unbekanntem Token → `'default'`.
- `DEFAULT_TEXT` – Texte und Tab-Titel der Standard-Ansicht.
- Bootstrap (`DOMContentLoaded`): `updateGroupFooter()` → `applyGroupFolder()` → pro Gruppe `loadGroupText()` (lädt `text.js`), bei Standard `applyGroupText(DEFAULT_TEXT)` + `applyDefaultLayout()`.

## Dateistruktur

```
weihnachtsgruss/
├── Weihnachts-Neujahrsgruss.html   # einzige Seite, alle Standard-Inhalte eingebettet
└── bilder/
    └── <gruppe>/                   # gpk, familie, freunde, viko,
                                    # maennerliga, freundeskreis
        ├── 1.jpg, 2.jpg, 3.jpg     # Puzzlebilder (immer genau drei)
        ├── kirche.jpg              # optional: ersetzt das Hero-Bild
        ├── krippe.jpg              # optional: ersetzt das Grusskarten-Bild
        └── text.js                 # Gruppentexte (siehe unten)
```

Eine neue Gruppe anzulegen braucht also: Ordner unter `bilder/`, Eintrag in `GROUP_FOLDERS`, Eintrag in `GROUP_TOKENS`, Eintrag in `GROUP_LABELS`, und `text.js` plus Bilder im Ordner.

## text.js – Gruppentexte

Jede Gruppe liefert ihre Texte als eine JS-Datei mit einer globalen Variable:

```js
gruppentext = {
  label:    "…",   // Kopfzeile über dem Hero + Browser-Titel
  badge:    "…",   // Badge auf der Grusskarte
  anrede:   "…",   // Zeile 1 der Karte
  text:     "…",   // Haupttext der Karte
  schluss:  "…",   // Zeile unter dem Text
  signatur: "…",   // Zeile unter dem Schluss (z. B. "Familie Gemeinder")
  footer:   "…",   // Dankzeile ganz unten (nur GPK belegt)
  titel1:   "…", titel2: "…", titel3: "…"   // Puzzletabs
};
```

`applyGroupText()` übernimmt die Werte in die Elemente mit den IDs `header-label`, `greeting-badge-text`, `greeting-anrede`, `greeting-text`, `greeting-schluss`, `greeting-signatur`, `footer-danke`, `tab-title-0..2`. **Leere Strings werden ausgeblendet** (`display:none`), nicht durch Standardtexte ersetzt.

**Laden:** dynamisches `<script>`-Tag statt `fetch()` – funktioniert damit auch per `file://`. Über HTTP wird per `?v=<timestamp>` der Cache umgangen.

## Bild-Logik und Fallback-Kette

- Alle Standard-Inhalte (Kathedrale, Krippe, drei Puzzlebilder, MP3) liegen als **Base64-Data-URIs** im `EMBEDDED_IMAGES`-Block – die Seite funktioniert als einzelne Datei, z. B. per Mail verschickt.
- `applyGroupFolder()` setzt die Puzzlequellen auf `bilder/<gruppe>/1..3.jpg` und tauscht Hero/Krippe per `swapImgIfPresent()` (Probeload: nur ersetzen, wenn die Datei existiert).
- Fallback bei fehlenden Dateien: eingebautes GPK-Bild, danach placehold.co-Platzhalter.

## Standard-Ansicht (ohne Parameter)

`applyDefaultLayout()` blendet alle Puzzle-Elemente aus (`puzzle-selector-section`, `puzzle-title-block`, `grid-size-slider`, `grid-size-label`, `shuffle-btn`, `feedback-banner`, `puzzle-layer`, `next-puzzle-btn`, Rückkehr-Button) und zeigt die Grusskarte sofort (`showGreetingDirectly()`). Der «Musik an»-Schalter bleibt sichtbar; der Hero-Untertitel wird neutral ersetzt.

## Musik

- Eingebettetes MP3 (Little Drummer Boy, Singing Bell) als Data-URI, `loop`.
- Browser-Autoplay-Sperre: Start erst nach erstem Klick/Tippen (`pointerdown`/`keydown`), danach `tryPlayMusic()`.
- Synthetischer Ton.js-Fallback (`startSynthFallback`) greift nur, wenn das Audio-Element fehlschlägt.

## Puzzle – Technik

**Spielmechanik:** Tausch-Puzzle. Die Teile liegen auf festen Feldern (`slots`), Bildinhalte werden per Drag & Drop oder Doppeltipp getauscht (`swapSlots()`). Zustand pro Bild **und** Teilezahl: `state.puzzleStates["<puzzleIndex>-<gridSize>"]` mit `pieces` (Permutation), `tabs`, `moves`, `solved`, `revealShown`.

**Teileformen (wichtigste Invariante):**

- `generateJigsawTabs(size, seed)` erzeugt je eine Richtungs-Matrix für horizontale (`horiz`) und vertikale (`vert`) Innenkanten, Werte `+1`/`-1`, Randkanten `0`.
- `traceJigsawPiecePath(ctx, x, y, w, h, shapeSlot, size, tabs)` zeichnet die Form. **Zwei Regeln, an denen alles hängt:**
  1. Die Form wird **vom Slot** bestimmt (`shapeSlot`), nie vom Bild-Teil – sonst passen Nachbarn nach einem Tausch nicht zusammen.
  2. **Vorzeichen-Konvention:** Bei rechts/unten zeigt `dir=+1` nach aussen (Nase), bei oben/links nach innen (Loch). Geteilte Kanten verwenden denselben Matrix-Wert und sind damit komplementär (Nase trifft Loch). Ein einziges negatives Vorzeichen an `topEdge`/`leftEdge` erzeugt flächendeckend Doppel-Nasen oder Doppel-Löcher – bei Änderungen an dieser Stelle die Komplementarität aller Kanten prüfen.

**Rendering:** `drawPuzzle()` zeichnet dunkle Zellhintergründe, dann jedes Teil per `drawSinglePiece()` (Clipping auf den Pfad, Bildausschnitt mit 22 % Überstand, goldener Rand). Das gezogene Teil schwebt mit Schatten.

**Schwierigkeitsgrad:** Schieber `<input type="range" id="grid-size-slider" min="3" max="10">`; `oninput` aktualisiert nur das Label (`updateGridSizeLabel`), `onchange` ruft `changeGridSize()` und baut das Puzzle neu um.

**Lösung & Aufdecken:** `countCorrectPieces()` zählt Teile am Heimatfeld; bei Vollendung löst sich das Puzzle auf (`puzzle-dissolve`) und die Grusskarte erscheint (`greeting-emerge`). Alternativ: `showGreetingDirectly()`.

## Sonstiges

- Versionierung: Fusszeile trägt «Version X.Y (Datum)» – daran erkennt man veraltete Kopien.
- Fusszeilen-Gruppenlinks sind im aktuellen Stand auskommentiert (Empfänger sollen nicht wechseln).
- Gruppenspezifische Felder `signatur` und `footer` kamen in Version 3.2 dazu; die Standard-Ansicht ohne Puzzle in 3.3.
- Testhinweise: über HTTP testen (Cache-Bust greift); per `file://` bleiben `text.js`-Änderungen abhängig vom Browser-Cache. Playwright eignet sich gut für Regressionstests (siehe Prüfung der Kanten-Komplementarität über einen Mock-Context auf `traceJigsawPiecePath`).

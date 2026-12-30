<p align="center">
  <img src="assets/BloodySnake.png" alt="Bloody Snake Logo" width="364">
</p>

# Bloody Snake

Ein modernes Neon-Arcade-Snake fürs Terminal, geschrieben in Blood.

- Flüssige 60-fps-Interpolation auf einem Subzellen-Pixel-Canvas (`▀`-Halbblöcke, Truecolor)
- Zwei Spielmodi: **Klassisch** (Wände töten) und **Portal** (die Ränder sind Tunnel)
- Combo-Multiplikator bis ×5, zeitlich begrenzter goldener Bonus, steigendes Tempo
- Partikel, Screen-Shake, schwebende Punkte, animiertes Menü und Pixel-Font-Logo
- Persistente Rekorde pro Modus
- Automatisch mitwachsendes Spielfeld, Zeilenlineal und kompaktes HUD in voller Terminalbreite

## Starten

Voraussetzungen: Blood (getestet mit `0.0.28`), ein Terminal mit Unicode-Halbblöcken und möglichst 24-Bit-Farbe. Das Minimum liegt bei 58×22 Zellen, empfohlen sind 100×30 oder größer.

```sh
blood run
```

Oder bauen und direkt starten:

```sh
blood build
./bloody_snake
```

## Steuerung

| Taste | Menü | Spiel |
|---|---|---|
| `←` `→` / `A` `D` / `Tab` | Modus wechseln | – |
| `↑` `↓` `←` `→` / `W` `A` `S` `D` | – | Lenken (Eingaben werden gepuffert) |
| `Enter` / `Leertaste` | Spiel starten | Im Pause-/Game-over-Screen: weiter bzw. nochmal |
| `P` / `Esc` | – | Pause / weiter |
| `R` | – | Sofort neu starten |
| `Q` | Spiel beenden | Zurück zum Menü |
| `Strg+C` | Beenden | Beenden |

Verliert das Terminal den Fokus, pausiert ein laufendes Spiel automatisch.

## Spielfeld & Zeilen

Das Spielfeld wird aus der aktuellen Terminalgröße berechnet und nutzt die verfügbare Fläche aus (2 Spalten × 1 Zeile pro Feld, gedeckelt auf 80×50 Felder):

| Terminal | Spielfeld |
|---|---|
| 58×22 (Minimum) | 25×17 |
| 80×24 | 36×19 |
| 100×30 | 46×25 |
| 120×36 | 56×31 |

Damit man die Zeile der Schlange sofort erkennt:

- Links läuft ein **Zeilenlineal** mit 1-basierten Nummern für jede Spielfeldzeile.
- Die Kopfzeile leuchtet mint und bekommt den Marker `▸`; die Zeile der Frucht ist rosa mit `·`, die Bonuszeile gold mit `◆`.
- Jede Spielfeldzeile ist genau eine Terminalzeile: abwechselnd helle/dunkle Zeilenbänder, eine klare helle Oberkante pro Zeile und dezente vertikale Hilfslinien machen das Raster eindeutig.

Zieht man das Terminalfenster während einer laufenden Runde größer, wächst das Spielfeld sofort mit. Beim Verkleinern bleibt die Runde erhalten, solange Schlange und Pickups hineinpassen; andernfalls startet sie sauber auf dem neuen Feld neu. Ist das Fenster zu klein (unter 58×22), friert das Spiel ein und zeigt einen Vergrößerungshinweis.

## Regeln & Punkte

- Jede normale Frucht gibt `10 × Combo` Punkte und lässt die Schlange um ein Feld wachsen.
- Isst du innerhalb von 4,5 Sekunden erneut, steigt der Combo-Multiplikator bis ×5. Läuft der Timer ab, fällt er auf ×1 zurück.
- Jede fünfte Frucht lässt für 7 Sekunden einen goldenen Bonus erscheinen: `50 × Combo` Punkte, ebenfalls mit Wachstum. Das HUD zeigt seinen Countdown.
- Das Tempo startet bei 150 ms pro Schritt und sinkt pro Frucht um 4 ms bis auf 62 ms.
- In **Klassisch** kosten Wandberührungen und Zusammenstöße mit dem eigenen Körper ein Leben. In **Portal** erscheinst du auf der gegenüberliegenden Seite. Das eigene Schwanzende darf man im selben Zug überfahren, in dem es sich weiterbewegt.

## Rekorde

Rekorde und der zuletzt gewählte Modus liegen in:

- `$XDG_DATA_HOME/bloody-snake/save.json`, falls `XDG_DATA_HOME` gesetzt ist,
- sonst `~/.local/share/bloody-snake/save.json`.

Fehlende oder beschädigte Dateien werden ignoriert und durch Standardwerte ersetzt.

## Entwicklung

```sh
blood check   # Typen, Ownership, Effekte
blood test    # 34 Logik-, Render-, Resize-, Eingabe- und Persistenztests
blood lint    # Stil- und Soundness-Lints
```

Aufbau:

- `game.blood` – reine, deterministische Spiellogik (Schlange, Kollisionen, Portal-Wrap, Combo, Bonus, Tempo, RNG, Save-Codec)
- `app.blood` – App-Zustand, Effekt-Partikel, Übergänge und Highscore-Markierung
- `pixels.blood` – Farb-/Pixel-Primitive, Capsule/Orb/Diamond-Renderer, 5×7-Blockfont, Halbblock-Blitting
- `scene.blood` – dynamische Spielfeld-Pixelszene mit Zeilenbändern und animierter Menü-Hintergrund
- `render.blood` – größenabhängiges Layout, HUD, Zeilenlineal, Menü, Countdown, Pause-/Game-over-Overlays, TUI-Canvas-Brücke
- `main.blood` – Terminal-Loop, Eingabe-Mapping, Fokus-Pause und Datei-Persistenz
- `game_tests.blood`, `render_tests.blood` – Tests

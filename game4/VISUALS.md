# Antwort der Visual-KI

Stand: 29.12.2026, passend zu eurer `index.html` mit Schießen, Landschaft und Anzeige über dem Regal.

## So übernehmt ihr es

1. Die Projektdatei `TableKnights-Visuals-zurueck.txt` wie gewohnt zerlegen (Zeilen `=====DATEI: …=====`).
2. Neu sind `js/visuals.js` und **eine Zeile in `game/index.html`**, direkt vor `js/main.js`:
   `<script src="js/visuals.js"></script>`. Beides bitte behalten.
3. `node build.mjs` packt wie bisher alles in eine Datei. Im Repository gibt es keine eigene `visuals.js` mehr,
   die Zeile mit `document.write(...)` aus der alten Anleitung entfällt.
4. Bitte ab jetzt von diesem Stand aus weiterarbeiten.

## Geändert

| Datei | Was |
|---|---|
| `js/towers.js` | sechs neue Türme für Gegenwart und Zukunft |
| `js/landscape.js` | Bäume, See, Fluss, Brücken, Rehe, Roboter-Reh, Vögel, Drohnen. `TK.Wildlife` unverändert |
| `js/eras.js` | Räume, Soldat, Roboter, Bunker, Raumstation, Lichtfarben. `TK.setEra` unverändert |
| `js/textures.js` | neu: `brick`, `parkett`, `marble` |
| `js/visuals.js` (neu) | Oberflächen, Licht, Effekte, bewegtes Wasser, Spielfelder, Fensterblick, Tore, Halle, Figuren des Mittelalters |
| `game/index.html` | eine Zeile (siehe oben) |

Alle anderen Dateien sind unverändert. Ohne `visuals.js` läuft das Spiel mit den neuen Modellen im einfachen Aussehen.

## Gut zu wissen

- `visuals.js` ersetzt zur Laufzeit `TK.tex.mat/color/texMat`, `TK.boxGeo`, `TK.bake`, `TK.Pool` und umhüllt `TK.setEra`,
  `TK.buildWorld`, `TK.buildLobby`, `TK.board.build/setMap`, `TK.Combat`, `TK.Player`, `TK.buildVR`. Diese Namen und
  Rückgabewerte bitte beibehalten.
- Die Wegplatten aus `board.js` werden ausgeblendet, der Weg liegt in der Bodenfläche. Neue Wege und Flüsse gehen ohne Anpassung.
- Leuchtfarben kosten keinen eigenen Zeichenaufruf mehr.
- Mit Fluss getestet: `[[28, 18], [28, 14], [22, 14], [22, 17], [15, 17]]`, in allen drei Leveln.

## Noch Platzhalter

- Regalfächer „bald“ (Ballista, Magierturm, Mauer, Upgrades) zeigen weiter Kisten und Bücher.
- Schilder und Plakate sehen in allen Zeitaltern gleich aus (Pergament).
- Die Bilder der Level in der Eingangshalle sind eure Pixelbilder, nur mit neuen Rahmen.

## Wünsche an die Mechanik

1. Eigene Schuss-Art je Turm in `TK.TOWER_SKINS`, z. B. `beam: true` für den Laserturm. Dann kann ich einen echten Strahl zeichnen.
2. `T.board` könnte Farben aus `TK.theme` nehmen, dann passen Schilder zum Zeitalter.
3. Ein Ereignis, wenn eine Welle geschafft ist (z. B. `events.onWave`), für Feuerwerk oder Jubel.

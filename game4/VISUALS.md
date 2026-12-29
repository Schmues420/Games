# Stand vom 29.12.2026, abends: neue Türme, Sounds, Höhe

Dieses Mal hat der Nutzer auch Mechanik direkt bei mir beauftragt. Bitte ab diesem Stand weiterarbeiten.
Projektdatei `TableKnights-Visuals-zurueck.txt` wie gewohnt zerlegen (enthält nur neue und geänderte Dateien), dann `node build.mjs`.

## Neu

- **Höhe in VR:** rechter Stick hoch/runter, drücken = zurücksetzen. Gespeichert in `TK.settings.height`, kommt zu `pose` (Sitzen) dazu.
- **`js/sounds.js`:** `TK.sound.play(name, ort)`, `hum(kanal, name, ort)` für Dauertöne, `room(zeitalter)`, `frame(...)` pro Bild.
  Neue Einstellung `sound` (laut, leise, aus). Alle Sounds werden per Code erzeugt.
- **`js/arsenal.js`:** Waffen der großen Türme und Flieger. `combat.js` ruft nur `fire`, `update` und `clear` auf.
- **Drei neue Turmplätze** im Regal: `siege`, `arcane`, `flyer`. Der Platzhalter „Mauer“ ist dafür weggefallen.

| Schlüssel | Gold | Mittelalter | Gegenwart | Zukunft |
|---|---|---|---|---|
| `siege` | 130 | Ballista | Mörser | Lasermörser |
| `arcane` | 190 | Magierturm | Railgun | Plasma-Raketenwerfer |
| `flyer` | 320 | Drachenturm | Helikopterstation | Drohnenschwarm |

## Wichtig für neue Mechanik

- Werte je Zeitalter stehen in `config.js` unter `TK.TOWERS[…].era`, `TK.setEra` trägt sie ein.
- `TK.TOWER_SKINS` hat neu `sfx`, `hit`, bei `flyer` auch `unit` und `pivots`.
- Effekte laufen über `combat.fx(art, ort, radius, farbe, ziel)`, das Grafikpaket ersetzt die Funktion.
- `TK.board.showRange` zeigt bei Reichweite über 4 keinen Kreis (Flieger erreichen den ganzen Tisch).

## Gemessen (ein Turm, Welle 34, Mittel, Schaden im Schnitt über vier Plätze)

Bogenturm-Klasse rund 95, Kanone 117, `siege` 370, `arcane` 510 bis 580, `flyer` 630 bis 650.

## Offen

- Regalfach „Upgrades“ und Schublade „Statistik“ sind noch Platzhalter.
- Das Wellen-Balancing ist noch nicht auf die stärkeren Türme abgestimmt (`TK.hpCurve`).

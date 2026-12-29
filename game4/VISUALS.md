# Grafikpaket für TableKnights

`visuals.js` tauscht Aussehen, Licht und Effekte aus. Die Spielregeln bleiben in `index.html`.

## Für alle, die an der Spiellogik arbeiten

In jeder neuen `index.html` muss diese eine Zeile **direkt vor dem letzten `<script>`-Block (Hauptprogramm)** stehen:

```html
<script src="visuals.js"></script>
```

Fehlt sie oder die Datei, läuft das Spiel im alten Aussehen weiter.

### Diese Schnittstellen bitte beibehalten

| Was | Warum |
|---|---|
| `TK.box`, `TK.bake(root, skip)`, `new TK.Pool(scene, vorlage, pivots, max)` mit `create()` und `sync(roots)` | werden ersetzt |
| `TK.tex.color(hex)`, `TK.tex.texMat(name, tint)`, `TK.tex.mat(key, opts)` | liefern die neuen Materialien |
| `TK.models.archer/cannon/frost` mit `userData.head`, `knight(def)` mit `legL`, `legR`, `arm`, `castle(w, d)` mit `flag`, `gate`, `hammer`, `horn`, `hourglass`, `book(farbe)`, `crate`, `deed`, `top`, `boot`, `bell`, `lantern`, `glove` | haben neue Modelle |
| `TK.buildWorld(scene)` gibt `{ colliders, tableRects, felt, spot, fieldW, fieldD, tableOuter }` zurück | der Raum wird komplett ersetzt |
| `TK.board.build`, `setMap(map)`, `map` (`path`, `castle`), `castle`, `grid`, `pathPts`, `pathCells`, `towerAt` | Weg, Wiese und Pflanzen lesen daraus |
| `TK.Combat` mit `towers`, `enemies`, `shots`, `puff`, `damage`, `place`, `lift`, `update`, `clear` | Effekte hängen sich hier an |
| `TK.buildVR({ renderer, scene, camera, state, player, spot, … })` | Startpunkt des Pakets |

### Neues einbauen

- **Neue Türme und Gegner** funktionieren ohne Änderung. Modelle aus `TK.box` bekommen automatisch gebrochene Kanten und neue Materialien. Gegner aus `TK.ENEMIES` nutzen die Ritterfigur mit ihren Farben: `scale` unter 0,95 ergibt den leichten Knappen, über 1,1 den schweren Ritter mit Hörnern.
- **Neue Geschosse** (`projectile`) behalten ihr eigenes Aussehen. Fertige Effekte: `TK.visuals.explosion(pos)`, `frostburst(pos)`, `sparks(pos, anzahl, farbe)`, `dust(pos, anzahl, farbe)`, `coins(pos, anzahl)`.
- **Baukasten** für eigene Modelle: `TK.visuals.kit` (`put`, `box`, `cyl`, `cone`, `sph`, `tor`, `shape`, Materialien `M(name, tint)`, `P(farbe, metall, rauheit, leuchten)`, `GOLD`, `IRON`, `BRONZE`).
- **Neue Karten** in `TK.MAPS` funktionieren ohne Änderung: Weg, Pflanzen und Torfackeln ziehen bei `setMap` mit.
- **Weg ohne `setMap` geändert:** nach dem Anpassen von `TK.board.pathPts` einmal `TK.visuals.refreshPath(renderer)` aufrufen.
- Pflanzen sind nur Deko. Sie verschwinden auf bebauten Feldern und kommen nach dem Abreißen zurück.

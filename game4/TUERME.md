# Türme einbauen (für den Code mit den Turm-Visuals)

Das Aussehen aller Türme steht in **einer** Datei: `js/towers.js`. Pro Zeitalter (`mittelalter`, `gegenwart`,
`zukunft`) gibt es drei Türme mit festen Rollen:

| Platz | Rolle |
|---|---|
| `archer` | schnell, einzelne Ziele |
| `cannon` | langsam, Flächenschaden |
| `frost`  | bremst Gegner |

Die Türme für Gegenwart und Zukunft sind Platzhalter.

## So muss ein Turm aussehen

Jeder Turm ist eine JavaScript-Funktion, die eine `THREE.Group` zurückgibt (Three.js r158):

```js
archer() {
  const g = new THREE.Group();
  // TK.box(Gruppe, Breite, Höhe, Tiefe, x, Unterkante y, z, Material)
  TK.box(g, 0.17, 0.03, 0.17, 0, 0, 0, C(0x2c3344));        // Sockel
  const head = new THREE.Group();                            // dreht sich zum Ziel
  head.position.y = 0.2;
  g.add(head);
  TK.box(head, 0.02, 0.02, 0.12, 0, 0.02, 0.06, C(0xff5a6e)); // Rohr zeigt nach +z
  g.userData.head = head;                                    // Pflicht
  return g;
}
```

- Grundfläche höchstens 0,18 × 0,18, Höhe etwa 0,2 bis 0,35. Boden bei `y = 0`, Mitte bei `x = z = 0`.
- `userData.head` ist Pflicht, muss direkt in `g` liegen und zeigt nach `+z`.
- `userData.spin = true` lässt den Kopf ständig drehen, statt zu zielen.
- Eigene `THREE.Mesh` mit eigener Geometrie gehen auch. Die Geometrie braucht `normal`, `uv` und einen Index.
- Farbe: `C(0xff0000)`. Leuchtend: `glow('eigenerName', farbe, leuchtfarbe)`. Textur: `TM('steel')`, Namen in `js/textures.js`.
- Möglichst wenige verschiedene Materialien pro Turm, dann bleibt es auf der Quest flüssig.

Danach unten in `TK.TOWER_SKINS` die Funktion bei `model` eintragen. Dort stehen auch Name, Beschreibung,
Schussfarbe (`shot`) und die Höhe, aus der geschossen wird (`muzzle`). Kosten, Schaden und Reichweite stehen in
`js/config.js` unter `TK.TOWERS`.

Zum Schluss `node build.mjs` ausführen, dann ist alles in `website/index.html`.

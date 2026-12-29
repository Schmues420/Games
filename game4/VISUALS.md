# Stand vom 29.12.2026, Abend: Startbildschirm, Handmenü, Fähigkeiten

Spielt online unter https://schmues420.github.io/Games/game4/. Wo der ältere Abschnitt darunter etwas anderes sagt, gilt dieser hier.

## Neu

- **Startbildschirm statt Eingangshalle.** `js/lobby.js` ist gelöscht, neu ist `js/start.js`. `TK.pick` hält Welt, Stufe und Seite, `TK.buildStart` baut Raum und VR-Tafel, `TK.startHtml` das Menü am Bildschirm. Zuletzt gespielte Welt: `TK.settings.last`.
- **Handmenü** (`handModel` in `main.js`): Reiter Welle, Türme, Fähigkeiten, dazu Einstellungen, Neu beginnen und Startmenü. Die Geldtafel gibt es nicht mehr.
- **Fähigkeiten** (`TK.SKILLS`): Schlag, Frost, Feld, Antrieb, je drei Stufen. Kauf in der Basis, gewirkt vom Tischrand. Zustand in `S.base.skills` und `S.cd`, Ausführung in `combat.arsenal.skill`. Der Notschlag ist weg, alte Spielstände bekommen dafür Stufe 1 der ersten Fähigkeit.
- **Sterne** über jedem Turm (`js/stars.js`): Zahl = Stufe, rosa oder blau = Spezialisierung. Höhe kommt aus `t.top`.
- **Rückfragen** über `askFirst(...)` beim Verkaufen, Neubeginnen und Verlassen einer laufenden Welle. „Ja“ reagiert erst nach einer Sekunde. Ein Turm in der Verkaufskiste geht bis zur Antwort zurück an seinen Platz.
- **Türme einschießen** (`launch`, `updateSlam`): jeder Turm fliegt, auch wenn man ihn direkt über dem Feld loslässt. Effekte `shot`, `trail`, `slam`, Töne `shoot`, `slam`.

## Offen

Alles ist nur im Browser und mit einer simulierten Quest 3 geprüft, nicht mit der echten Brille. Die Fähigkeiten sind in der Balance unten nicht eingerechnet.

---

# Stand vom 29.12.2026, spät: Upgrades, Basis-Menü, selbst fliegen

Der Nutzer hat wieder Mechanik direkt bei mir beauftragt. Bitte ab diesem Stand weiterarbeiten.
`TableKnights-Visuals-zurueck.txt` zerlegen (nur neue und geänderte Dateien), dann `node build.mjs`.

## Neu

- **Türme aufwerten** (`TK.UPGRADE`, `TK.MASTERY`, `TK.towerStats` in config.js): Stufe 1 bis 3, danach eine von zwei Spezialisierungen.
  `t.def` ist jetzt eine eigene Kopie je Turm. Nach Änderungen an `lvl` oder `mast` immer `combat.retune(t)` aufrufen.
- **Zielwahl** `t.aim`: Erster, Letzter, Stärkster, Nächster.
- **Menüs** (`js/menu.js`): `menu.open(ort, höhe, () => ({ title, lines, buttons }))`. Zeigefinger oder Klick auf Turm bzw. Basis.
- **Basis** (`TK.BASE`, Zustand in `S.base`): eigener Flieger, Notschlag, Schatzkammer, Reparieren, Automatik. Dazu Zinsen am Wellenende.
- **Selbst fliegen** (`js/pilot.js`, Werte in `TK.CRAFT`): `S.pilot` ist wahr, solange man im Cockpit sitzt. Das `rig` wird dabei auf 0,05 verkleinert,
  `scene.onBeforeRender` rechnet Lampen passend um. Beim Wellenende steigt man automatisch aus.
- **Gegner:** Schildträger (`block`), Bauern in Gruppen, Heiler (`heal`), Boss alle 10 Wellen. Namen je Zeitalter in `TK.FOES`.
- **Wellenvorschau** auf der Anzeige (`TK.wavePreview`), Tempo x1 bis x3.
- **Augenhöhe:** Jeder Start beginnt im Stehen. Wer sitzt, wird auf 1,65 m angehoben (`lift` in vr.js). `pose` und Höhe werden nicht mehr gespeichert.
- `combat.damage(e, schaden, quelle)`: dritter Wert = Turm oder Flieger, für die Statistik `t.done` und `t.kills`.

## Balance

`TK.hpCurve` ist neu und mit einem simulierten Spieler über 50 Wellen abgestimmt (ohne Flieger, Notschlag und Schatzkammer):
Leicht gewonnen ohne Verlust, Mittel gewonnen mit 4 von 20 Leben, Schwer verloren in Welle 50.

## Speicherstand

`towers` ist jetzt `[typ, spalte, zeile, stufe, spezialisierung, ziel, bezahlt]`, `bench` ebenso ohne Feld, neu ist `base`. Alte Stände werden weiter gelesen.

## Offen

Schublade „Statistik“ ist noch Platzhalter.

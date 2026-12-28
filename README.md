# Spiegeltisch AR

WebXR-App für die Meta Quest: der Tisch eines sehr reichen Bäckers im eigenen Zimmer. Gepresste Mehlblöcke zerkleinern, eine gerade Linie legen, wegpusten.

## Bedienung

Greifen: Trigger oder Grifftaste halten, mit bloßen Händen Daumen und Zeigefinger zusammenhalten.

| Was | Wie |
|---|---|
| Tisch hinstellen | auf den Boden zielen, klicken. Halten und Hand heben oder senken ändert die Höhe |
| Paket aufschneiden | Messer durch die Folie ziehen. Paket nehmen und schütteln: Mehl rieselt aus dem Schlitz. Mehrere Schnitte öffnen es ganz, dann lässt es sich ausschütten |
| Folie abreißen | mit beiden Händen ziehen oder mit dem Hammer schlagen |
| Blöcke zerkleinern | mit beiden Händen zerreißen mit dem Hammer schlagen oder mit dem Messer durchschneiden. Fester schlagen ergibt mehr Stücke und Mehl |
| Mehl bewegen | Teigkarte für große Mengen, Rasierklinge für die Linie. Unten auf der Platte führen |
| Linie legen | den gestrichelten Streifen im goldenen Feld füllen, den Rest aus dem Feld schieben |
| Wegpusten | ab 90 % Kopf nah an die Linie, seitlich neigen |
| Alles neu | nach dem Pusten neben den Tisch klicken |
| Tisch versetzen | neben dem Tisch lange drücken |

Was herunterfällt, kommt nach 5 Sekunden zurück auf den Tisch. Der Tisch ist nicht echt: nicht aufstützen.

## Technik

- `index.html` enthält alles, ohne Build-Schritt. three.js (Grafik) und Rapier (Physik) kommen von jsDelivr.
- Das Mehl ist ein Höhenfeld mit Massenerhaltung und Schüttwinkel und rechnet in einem eigenen Thread.
- Größen, Schwierigkeit (`goal`, `zone`), Schlagstärke (`hitSpeed`) und Rückkehrzeit (`respawn`) stehen oben im Skript unter `CFG`.

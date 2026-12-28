# Der reiche Bäcker AR

WebXR-App für die Meta Quest: der Tisch eines sehr reichen Bäckers im eigenen Zimmer. Gepresste Mehlblöcke zerkleinern, eine gerade Linie legen, wegpusten.

## Bedienung

Greifen: Trigger oder Grifftaste halten, mit bloßen Händen Daumen und Zeigefinger zusammenhalten oder eine Faust machen.

### Modi

- **Puls halten:** Der Puls startet bei 120 und sinkt immer schneller, sobald Mehl auf dem Tisch liegt. Jede weggepustete Linie treibt ihn hoch, eine saubere Linie mehr. Unter 60 ist die Runde vorbei. Der Rekord wird im Browser gespeichert.
- **Sandbox:** alles ausprobieren, ohne Zeitdruck.

Die goldene Klingel vorn rechts am Tisch öffnet jederzeit das Menü. Der Puls steht dann still.

| Was | Wie |
|---|---|
| Tisch hinstellen | auf den Boden zielen, klicken. Halten und Hand heben oder senken ändert die Höhe |
| Paket aufschneiden | Messer durch die Folie ziehen. Paket nehmen und schütteln: Mehl rieselt aus dem Schlitz. Mehrere Schnitte öffnen es ganz, dann lässt es sich ausschütten |
| Folie abreißen | mit beiden Händen ziehen oder mit dem Hammer schlagen |
| Blöcke zerkleinern | mit beiden Händen zerreißen mit dem Hammer schlagen oder mit dem Messer durchschneiden. Fester schlagen ergibt mehr Stücke und Mehl |
| Mehl bewegen | Teigkarte für große Mengen, Rasierklinge für die Linie. Unten auf der Platte führen |
| Mehl mit den Händen | Finger und Handfläche schieben es. Grifftaste oder Faust nimmt eine Handvoll, Fingerspitzen nehmen eine Prise |
| Mehl werfen | mit Schwung loslassen, oder offene Hand schwingen |
| Aus der Hand pusten | Hand nach oben öffnen und zum Mund führen |
| Linie legen | den gestrichelten Streifen im goldenen Feld füllen, den Rest aus dem Feld schieben |
| Wegpusten | ab 90 % Kopf nah an die Linie, seitlich neigen |
| Alles neu | in der Sandbox nach dem Pusten neben den Tisch klicken, sonst über das Menü |
| Tisch versetzen | neben dem Tisch lange drücken |

Was herunterfällt, kommt nach 5 Sekunden zurück auf den Tisch. Der Tisch ist nicht echt: nicht aufstützen.

## Technik

- `index.html` enthält alles, ohne Build-Schritt. three.js (Grafik), Rapier (Physik) und das WebXR-Handmodell kommen von jsDelivr.
- Das Mehl ist ein Höhenfeld mit Massenerhaltung und Schüttwinkel und rechnet in einem eigenen Thread.
- Größen, Schwierigkeit (`goal`, `zone`), Schlagstärke (`hitSpeed`) Rückkehrzeit (`respawn`), Puls (`pulse`), Hautfarbe (`skin`) und Körper (`body`) stehen in `index.html` oben im Skript unter `CFG`.

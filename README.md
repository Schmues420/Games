# Spiegeltisch AR

WebXR-App für die Meta Quest: ein großer Spiegeltisch mit gepressten Mehlklumpen und Rasierklinge, der im echten Raum steht.

## Bedienung

| Was | Controller | Hände |
|---|---|---|
| Tisch hinstellen | auf den Boden zielen, Trigger | auf den Boden zielen, Daumen und Zeigefinger zusammen |
| Tischhöhe | beim Hinstellen halten und Hand heben/senken, oder Stick hoch/runter | halten und Hand heben/senken |
| Klumpen oder Klinge greifen | Trigger oder Grifftaste halten | Finger zusammenhalten |
| Klumpen zerreißen | mit beiden Händen greifen, auseinanderziehen | genauso |
| Klumpen teilen | mit der Klinge von oben hacken | genauso |
| Linie formen | Klinge unten am Glas führen, von vorn und hinten schieben | genauso |
| Wegpusten (ab 90 %) | Kopf nah an die Linie, seitlich neigen | genauso |
| Neue Klumpen (nach dem Pusten) | neben dem Tisch kurz klicken | genauso |
| Tisch versetzen | neben dem Tisch lange drücken | genauso |

Der Tisch ist nicht echt: nicht aufstützen.

## Veröffentlichen

`index.html` ins Repository laden, dann unter Settings → Pages den Branch `main` auswählen. AR braucht https, das liefert GitHub Pages mit.

## Anpassen

Größen, Schwierigkeit (`goal`, `minLine`), Pusteabstand und Kopfneigung stehen oben im Skript unter `CFG`.

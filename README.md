# Line Tower Wars

Browser-Spiel nach dem Prinzip der Warcraft-3-Custom-Maps „Line Tower Wars“ und „Hero Line Wars“. Eine einzige HTML-Datei, ohne Build-Schritt, für iPhone Safari gebaut.

**Spielen:** https://olfbert.github.io/towerwars

## Spielprinzip

- **Verteidigen:** Gegner kommen oben aus dem Tor und laufen den kürzesten Weg zum Burgtor unten. Mit Türmen baust du ein Labyrinth, der Weg darf aber nie ganz gesperrt sein.
- **Angreifen:** Unter „Senden“ kaufst du Einheiten, die auf der Gegnerbahn starten.
- **Income:** Jede gesendete Einheit erhöht dein Income dauerhaft. Ausgezahlt wird alle 12 Sekunden, Kills bringen Kopfgeld.
- **Türme ausbauen:** Jeder Turm geht bis Stufe 15. Auf Stufe 10 wählst du einen von zwei Pfaden:

  | Turm | Trifft | Pfad A | Pfad B |
  |---|---|---|---|
  | Pfeilturm | Boden, Luft | Scharfschütze: Schaden, Reichweite | Salve: mehrere Ziele |
  | Frostturm | Boden | Eiszeit: Frostwelle, auch Luft | Splitter: Flächenschaden |
  | Magieturm | Boden, Luft | Arkan: riesiger Einzelschaden | Kettenblitz: springt weiter |
  | Kanone | Boden | Mörser: Reichweite, Explosion | Brandbombe: Brand |
  | Balliste | Luft (+50 %) | Flak: Fläche gegen Flieger | Harpune: auch Boden |

- **Luft:** Krähen, Greif und Drache fliegen geradeaus über das Labyrinth zur Burg.
- **Aufwerten:** Jede Einheitenart lässt sich auf Stufe 2 (+50 % Leben) und Stufe 3 (+120 % Leben) bringen, beide etwas schneller. Gilt für alle danach geschickten Einheiten dieser Art, auch im PvP.
- **Konter:** 4 Schadensarten (Stich, Normal, Magie, Belagerung) gegen 4 Rüstungsarten (Leicht, Mittel, Schwer, Befestigt).
- **Leben:** Kommt eine Einheit durch, verliert der Verteidiger Leben. Optional bekommt der Absender eins dazu.

## Modi

- **Gegen die KI** in drei Stufen. Die KI baut ein Schlangen-Labyrinth, wählt Türme passend zu deinen Einheiten und schickt Einheiten gegen deine Schwächen.
- **PvP per Raumcode** über PeerJS (WebRTC). Funktioniert über GitHub Pages, nicht in der Claude-Vorschau.

## Steuerung

- Turm wählen, aufs Feld tippen. Ziehen baut eine ganze Reihe.
- Turm antippen: ausbauen oder verkaufen. Ein Turm, der jünger als 5 Sekunden und nicht ausgebaut ist, wird voll erstattet.
- Kleine Bahn antippen: zwischen eigener Bahn und Gegnerbahn wechseln.
- Am Rechner: `1`–`6` Türme, `Q W E R T Z U I O P Ü` Einheiten senden, `A` ausbauen, `V` verkaufen, `Esc` abbrechen.

## Aufbau des Codes

Alles steht in `index.html`, gegliedert in Abschnitte:

| Abschnitt | Inhalt |
|---|---|
| Konfiguration | Alle Spielwerte: Türme, Einheiten, Konter-Tabelle, Wellen, Gold |
| Wegfindung | Dijkstra-Flussfeld vom Burgtor aus, 8 Richtungen, keine Ecken abschneiden |
| Bahn | Eine Bahn = ein Spieler: Gold, Income, Leben, Türme, Einheiten, Schüsse |
| KI | Bauplan, Konter-Wahl, Senden |
| Spiel | Zeit, Auszahlung, neutrale Wellen, Sieg |
| Netzwerk | PvP: jede Seite simuliert die eigene Bahn, übertragen werden Senden, Durchbrüche und ein Schnappschuss zum Zuschauen |
| Grafik | Alles aus Code gezeichnet. Für eigene Assets nur `drawTower`, `drawCreep`, `drawShot` und den Bahn-Hintergrund austauschen |

Einstellungen und die Bilanz gegen die KI werden in IndexedDB gespeichert.

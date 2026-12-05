# Line Tower Wars

Browser-Spiel nach dem Prinzip der Warcraft-3-Custom-Maps „Line Tower Wars“ und „Hero Line Wars“. Eine einzige HTML-Datei, ohne Build-Schritt, für iPhone Safari gebaut.

**Spielen:** https://olfbert.github.io/towerwars

## Spielprinzip

- **Verteidigen:** Gegner kommen oben aus dem Tor und laufen den kürzesten Weg zum Burgtor unten. Mit Türmen baust du ein Labyrinth, der Weg darf aber nie ganz gesperrt sein.
- **Angreifen:** Unter „Senden“ kaufst du Einheiten, die auf der Gegnerbahn starten.
- **Income:** Jede gesendete Einheit erhöht dein Income dauerhaft. Ausgezahlt wird alle 12 Sekunden, Kills bringen Kopfgeld.
- **Türme ausbauen:** Jeder Turm geht bis Stufe 15 (bis Stufe 5 +25 % Schaden je Stufe, danach +7 %). Auf Stufe 10 wählst du einen von zwei Pfaden:

  | Turm | Trifft | Pfad A | Pfad B |
  |---|---|---|---|
  | Pfeilturm | Boden, Luft | Scharfschütze: Schaden, Reichweite | Salve: mehrere Ziele |
  | Frostturm | Boden | Eiszeit: Frostwelle, auch Luft | Splitter: Flächenschaden |
  | Magieturm | Boden, Luft | Arkan: riesiger Einzelschaden | Kettenblitz: springt weiter |
  | Kanone | Boden | Mörser: Reichweite, Explosion | Brandbombe: Brand |
  | Balliste | Luft (+50 %) | Flak: Fläche gegen Flieger | Harpune: auch Boden |

- **Luft:** Krähen, Greif und Drache fliegen geradeaus über das Labyrinth zur Burg.
- **Aufwerten:** Jede Einheitenart geht bis Stufe 10 (je Stufe +40 % Leben, etwas schneller). Senden kostet dafür je Stufe 25 % mehr und bringt entsprechend mehr Income und Kopfgeld. Auf Stufe 5 und 10 entwickelt sie sich weiter:

  | Einheit | Stufe 5 | Stufe 10 |
  |---|---|---|
  | Wichtel | Kobold: +15 % Tempo | Dämon: zerfällt beim Tod in 2 Wichtel |
  | Söldner | Veteran: −15 % Schaden | Champion: −30 % Schaden |
  | Flitzer | Renner: Sprint nach Treffern | Blitz: Sprint, weicht 25 % aus |
  | Krähen | Raben: 4 pro Sendung | Geier: 5 pro Sendung, weichen 20 % aus |
  | Schwarm | Wespen: 8 pro Sendung | Brut: 10 pro Sendung, heilen sich |
  | Golem | Erzgolem: heilt sich | Titan: heilt sich, nicht zu bremsen |
  | Heiler | Druide: heilt 8 %/s | Orakel: heilt 12 %/s, großer Umkreis |
  | Greif | Roch: +15 % Tempo | Phönix: schnell, weicht 25 % aus |
  | Ritter | Paladin: Schutzaura 15 % | Templer: Schutzaura 25 %, gepanzert |
  | Drache | Lindwurm: heilt sich | Urdrache: heilt sich, kostet 3 Leben |
  | Koloss | Behemoth: kostet 4 Leben | Gigant: kostet 5 Leben, nicht zu bremsen |

  Gilt für alle danach geschickten Einheiten dieser Art, auch im PvP.
- **Specials** (eigener Reiter): sehr teure Einzelstücke

  | Special | Kosten | Leben | Fähigkeit |
  |---|---|---|---|
  | Saboteur | 1.500 | 7.000 | lähmt alle Türme in 2 Feldern Umkreis, kostet 4 Leben |
  | Sturmhexe (Luft) | 2.500 | 4.800 | lähmt alle 4 s die 3 stärksten Türme für 5 s, kostet 4 Leben |
  | Urzeit-Titan | 5.000 | 55.000 | nicht zu bremsen, braucht rund 15 Türme auf Stufe 15, kostet 10 Leben |
  | Weltendrache (Luft) | 5.000 | 66.000 | braucht rund 15 Luftabwehr-Türme auf Stufe 15, kostet 10 Leben |

- **Wellen verstärken:** Die Karte „Wellen“ unter „Aufwerten“ macht die automatischen Wellen auf der Gegnerbahn stärker: Ihre Einheiten steigen mit auf (inklusive Evolutionen), alle 2 Stufen kommt eine Einheit mehr pro Welle.
- **Konter:** 4 Schadensarten (Stich, Normal, Magie, Belagerung) gegen 4 Rüstungsarten (Leicht, Mittel, Schwer, Befestigt).
- **Leben:** Kommt eine Einheit durch, verliert der Verteidiger Leben. Optional bekommt der Absender eins dazu.

## Modi

- **Spielmodus Klassisch:** Start mit 60 Gold, die Gegner kommen sofort.
- **Spielmodus Aufbau:** Start mit 25.000 Gold und 1:30 Bauphase ohne Einheiten und Wellen. In der Bauphase gibt Verkaufen alles zurück, Senden geht erst danach. Gegen die KI lässt sich die Bauphase mit einem Tipp auf die Zeit oben abkürzen. Gilt auch im PvP (der Gastgeber wählt).

- **Gegen die KI** in fünf Stufen. Die KI baut ein Schlangen-Labyrinth, wählt Türme passend zu deinen Einheiten, schickt Einheiten gegen deine Schwächen und entwickelt ihre Lieblingseinheiten.

  | Stufe | Besonderheit |
  |---|---|
  | Leicht | kein Labyrinth, keine Einheiten-Upgrades |
  | Mittel | einfaches Labyrinth, gelegentliche Upgrades |
  | Schwer | langes Labyrinth, gezielte Konter und Evolutionen |
  | Experte | Einheiten starten 1 Stufe höher, +10 % Income |
  | Albtraum | Einheiten starten 2 Stufen höher, +20 % Income, sehr schnell |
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

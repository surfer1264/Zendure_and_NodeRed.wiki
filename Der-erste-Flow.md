# Der erste Flow 

Wir wollen den SoC Level unseres Solarflow-Hubs auslesen und in der Debug-Spalte ausgeben.

Dafür brauchen wir den Namen der Entität des SoC-Level.

## Name der Entität finden: SoC Level 

Einstellungen => Geräte und Dienste => Zendure HA Integration => Eurer Hub

Sucht nach "Batterieladezustand (SoC)

<img width="900" alt="image" src="https://github.com/user-attachments/assets/c677d946-4f9e-47f3-acd3-b25da3d061e5" />

## Der erste Flow

- Öffen den Arbeitsbereich von NodeRed
- Ziehe einen **Inject **Knoten aus der Palette (links) in den Arbeitsbereich
- Ziehe einen **current state** Knoten in den Arbeitsbereich
- Ziehe einen **Debug**-Knoten in den Arbeitsbereich

<img width="942" height="508" alt="image" src="https://github.com/user-attachments/assets/cb4d3a4d-e77f-478a-901e-023c29bb8edd" />

- Der Blaue Punkt zeigt an: **Neu** oder **Änderung** des Flows
- Das rote Dreieck zeigt an: **Fehler** oder **keine korrekte KOnfiguration
<br>
Wir verbinden die Knoten (einfach mit der Maus)

<img width="695" alt="image" src="https://github.com/user-attachments/assets/e62f3930-1299-4ac1-9ca2-c268cb391416" />


## Der Inject Knoten

Dieser Knoten startet den Flow
- entweder manuell 
- einmalig bei Start, automatisch, wenn das  passende Häckchen gesetzt ist
- regelmäßig, wenn die Wiederholung gesetzt ist

<img width="900" alt="image" src="https://github.com/user-attachments/assets/e3056d1f-490b-4975-b15b-f024f4011981" />

## Der current-state Knoten

Hiermit fragen wir den Zustand unseres SoC-Levels ab

- Wir vergeben einen Namen "SoC"
- Wir suchen die Entität des Batteriezustandes unseres Solarflow aus der Liste der Entitäten heraus.

<img width="1278" height="767" alt="image" src="https://github.com/user-attachments/assets/1f92415f-e787-430a-8747-9b93a1ed87fa" />










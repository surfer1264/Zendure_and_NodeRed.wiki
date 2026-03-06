# Der erste Flow 

Wir wollen den **SoC Level** (Ladezustands) unseres Solarflow-Hubs auslesen und in der Debug-Spalte ausgeben.

Dafür brauchen wir den Namen der Entität des SoC-Level. Dieser Schritt ist nicht unbedingt notwendig, aber jeder sollte wissen, wo er die Namen der Entitäten der Geräte findet. Bei 100 Geräten sind existieren schnell 1000 Entitäten. Kein Mensch kann sich das merken.

## Name der Entität finden: SoC Level 

**Einstellungen** => **Geräte und Dienste** => **Zendure HA Integration** => Eurer Hub 

Sucht nach "Batterieladezustand (SoC)" und kopiert den Namen in die Zwischenablage.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/c677d946-4f9e-47f3-acd3-b25da3d061e5" />

## Der erste Flow

Lernen durch Machen

1️⃣ 

- Öffne den Arbeitsbereich von NodeRed
- Ziehe einen **Inject** Knoten aus der **Palette** (links) in den Arbeitsbereich
- Ziehe einen **current state** Knoten in den Arbeitsbereich
- Ziehe einen **Debug**-Knoten in den Arbeitsbereich

<img width="942" height="508" alt="image" src="https://github.com/user-attachments/assets/cb4d3a4d-e77f-478a-901e-023c29bb8edd" />

- Der Blaue Punkt zeigt an: **Neu** oder **Änderung** des Flows
- Das rote Dreieck zeigt an: **Fehler** oder **keine korrekte Konfiguration**

<br>

2️⃣ Wir verbinden die Knoten zunächst (einfach mit der Maus), und schauen uns dann die Konfigurationsdialoge für jeden Knoten an.

<img width="695" alt="image" src="https://github.com/user-attachments/assets/e62f3930-1299-4ac1-9ca2-c268cb391416" />

<br>

Ein **Doppelklick** auf eine Node öffnet den **Konfigurationsdialog** für die jeweilige Node.
## Der Inject Knoten

Dieser Knoten startet einen Flow
- entweder manuell 
- einmalig bei Start, automatisch, wenn das  passende Häckchen gesetzt ist
- regelmäßig, wenn die Wiederholung gesetzt ist


Ein Doppelklick auf den Node öffnet den jeweiligen Konfigurationsdialog


<img width="900" alt="image" src="https://github.com/user-attachments/assets/e3056d1f-490b-4975-b15b-f024f4011981" />

## Der current-state Knoten

Hiermit fragen wir den Zustand unseres SoC-Levels ab

- Wir vergeben einen Namen "SoC"
- Wir suchen die Entität des Batteriezustandes unseres Solarflow aus der Liste der Entitäten heraus. (Feld Entity-ID)
- Fertig

<img width="900"  alt="image" src="https://github.com/user-attachments/assets/1f92415f-e787-430a-8747-9b93a1ed87fa" />


## Der Debug Knoten

...ist hilfreich um die Ergebnisse der vorhergehenden Knoten sichtbar zu machen.

...hier gibt es zunächst nicht viel zu konfigurieren

<img width="900" alt="image" src="https://github.com/user-attachments/assets/d449cd2c-cebe-456a-809d-9008e3e9818a" />


## Deploy

Nachdem wir den **current state** Knoten konfiguriert haben ist **das rote Dreieck verschwunden**. Der Flow kann fehlerfrei gespeichert werden.
**Deploy** Button rechts oben drücken. Danach verschwinden auch die blauen Punkte.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/9ef716e8-311a-4339-99a8-89b7a905ca26" />



## Ergebnis

Wenn Ihr im Inject-Knoten, den Haken gesetzt habt für sofortiges Ausführen

oder 

Ihr auf den Knopf vor dem Inject-Knoten gedrückt habt (roter Pfeil im Bild)

dann sollte das Ergebnis in der rechten Seitenleiste im Debug-Register, wie folgt aussehen:

- Im Debug-Register steht der Wert der Entität des SoC: 78
- Unter dem current-State Knoten kann man ebenfalls den aktuellen Zustandswert sehen.


<img width="900" alt="image" src="https://github.com/user-attachments/assets/a59a3e71-4027-4930-89aa-393726e2d7f5" />


## Der erste Flow ist gebaut 🎉 

## Kontrollfrage

1. Wo findet man die Sensnornamen? 
 - Einstellungen => Geräte/Dienste => passende Integration wählen
 - Einstellungen => Geräte/Dienste => Entitäten
2. Wie öffnet man den Konfigurationsdialog einer Node? (Doppelklick mit der Maus)
3. Wie starte ich manuell einen Flow über einen Inject Knoten? (Klick auf den kleinen Auslösebutton vor dem Knoten)





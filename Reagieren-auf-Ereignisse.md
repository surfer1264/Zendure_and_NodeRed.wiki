- Wir können Sensoren auswerten (`current-state Knoten`)
- Wir können Aktionen veranlassen (`action Knoten`)
- Wir können Nachrichten erzeugen (auch ein `action Knoten`)

Bisher wird der Flow aber getriggert von einem `inject Knoten` , der manuell oder zeitgesteuert ist.

Wie eingangs beschrieben: HA ist ein **ereignisgesteuertes** System. Es speichert Daten und jede Veränderung kann einen Aktion auslösen.

## der event-state Knoten

Dieser Knoten wird fast genauso konfiguriert, wie der `current-state Knoten`

Dieser Knoten lauscht auf dem Event-Bus und fängt die für ihn bestimmten Nachrichten ab. Konkret konfigurieren wir den Knoten so, dass er die Nachrichten zum Batterieladezustand abhört. Jede Änderung wird diesen Knoten triggern.

1️⃣ `event-state` Knoten in den Arbeitsbereich ziehen

<img width="900" alt="image" src="https://github.com/user-attachments/assets/7bb228d3-7f95-48d3-9800-59c86372f6f5" />

2️⃣ Konfiguration: Wir wählen den Sensor unseres Batterieladezustands aus

<img width="900" alt="image" src="https://github.com/user-attachments/assets/10e52c94-2f96-400f-8780-97ad3550eaa6" />

3️⃣ Bedingung: Wir setzen die Bedingung if state < 10. Hier kann man übrigen auch die Dauer angeben, die die Änderung existieren muss. Beispiel: Der Status < 10 muss mind. 60 Sekunden anhalten, bevor irgendwas passiert.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/02721023-fcff-43be-9938-74b199785043" />

## Der event-Flow

Der Flow sieht jetzt etwas wild aus, nach dem Herstellen der Verknüpfungen.

**Deploy** nicht vergessen und WARTEN. Bei **JEDER Änderung des SoC** wird jetzt eine Meldung in der linken Seitenleiste des HA auftauchen.

Unter dem `event-state Knoten` (Name SoC Event) steht das kleine Wörtchen "running". Dies bedeutet: "Ich warte auf eine Nachricht"

<img width="900" alt="image" src="https://github.com/user-attachments/assets/86d96533-4eb7-482d-afc6-901e1a5c04a6" />

Nach einer kurzen Zeit steht unter dem Knoten eine "53 at Mar 154, 14:25". Der Soc hat sich verändert auf den Wert 53% um 14:25. In der linken Seitenleiste habt Ihr nun eine Nachricht.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/b55ffb25-8b64-4196-b03a-5bcd9e1d5397" />






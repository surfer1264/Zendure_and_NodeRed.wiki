NodeRed lebt von Nachrichten (**Messages**)

Jeder Knoten 
* erzeugt Messages
* gibt seine Messages weiter an den nächsten Knoten
* kann Messages anreichern

Das Format ist ein JSON-Format entweder als
* Name-Wert-Paar, z.B.: "anwesend": true, oder „SoC“: 39
* Liste (Tabelle von Werten)

## Das Nachrichtenobjekt

1️⃣ 
Wir konfigurieren den Debugknoten wie folgt. Damit erreichen wir, dass das vollständige Nachrichtenobjekt angezeigt wird.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/d5ca2e4e-6750-485e-8fd9-40f96002356b" />

2️⃣ 
**DEPLOY** nicht vergessen
 
3️⃣ 
Wir schauen auf den Konfigurationsdialog des "cuurent state" Knoten, mit dem wir den Batterieladezustand abholen.

Dort werden zwei Wertepaare (Standard) konfiguriert

- msg.payload: entity.state als string
- msg.data: entity

Und das schauen wir uns im Ergebnis gleich an, nach Ablauf des Flows.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/4ecf1381-cfc3-47b2-ab6c-dc0f38066a25" />


4️⃣ 
Wir starten den Flow und blenden die rechte Seitenleiste mit dem Debug-Register ein. Das Debug-Register enthält nun die Nachricht, die der Debug-Node ausgibt.

Hier können wir sehen, was der "cuurent state" Knoten geliefert hat:

- msg.payload: entity.state als string => **payload: "39"**
  - dem Feld _payload_ ist der Wert von _entity.state_ zugewiesen
  - übersetzt: entity.state ist der Status (Wert) des Batteriezustandes (39), den wir in dem Knoten abgefragt haben.
- msg.data: entity => data: object 
  - dem Feld _data_ ist das _(Daten-)Objekt der Entität_ mit allen seinen Attributen zugewiesen worden.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/425a4d8a-9503-4f4b-9dfe-d73be17b79e5" />

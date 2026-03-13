Wie kann man Nachrichten versenden, die vielleicht über Ausnahmesituationen informieren

<img width="900" alt="image" src="https://github.com/user-attachments/assets/ea686cec-fd90-4f28-8cce-a9106a0cf7dd" />

## die Benachrichtigung 

Wir nutzten wieder einen action-Knoten und ziehen diesen in den Arbeitsberreich und verknüpfen, den wie gezeigt.

Wir wählen nun die Aktion aus, siehe Bild.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/ab91fce2-0be6-4191-a035-5af19b90871c" />

Wir geben dem Action Knoten noch einen Namen: “SoC melden”

Und definieren die Nachricht , die im Benchrichtigungafenster in der linken Spalte von HA zu sehen sein wird.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/02ae492b-ca14-4cbf-9939-1f95f975e5c5" />

Der Aufbau der Nachricht ist ein typische JSON Aufbau

`{"message":"SOC {{payload}}%","title":"Zustand"}`

Die Nachricht besteht aus zwei Wertpaaren

- message: Wert
  - Schlüsselwort “message”: Wert “SOC {{payload}}%“
  - payload beinhaltet dabei den übermittelten Wert des vorherigen Knotens 
- title: Wert
  - Schlüsselwort “title”: Wert “Zustand”



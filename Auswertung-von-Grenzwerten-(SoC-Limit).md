Bisher haben wir 

- einen Sensor (den Batterieladezustand) ausgelesen
- einen Helfer angelegt (`Batterie_kritisch`)
- den Helfer mit einer Aktion `input_boolean.turn_on` auf den Wert "on" gesetzt

Nächster Teil der Übung:
Der Helfer `Batterie_kritisch` soll nur auf "on"  gesetzt werden, wenn der Batterieladezustand kleiner "WERT" ist (z.B. kleiner 10%)

## current-state Knoten kann Entscheidungen treffen 

Wir ändern in unserem Testflow in der Konfiguration des `current_state` Knoten zwei Dinge (siehe Bild)

- if state < 10
- msg.payload wird als "number" (Zahl) weitergegeben

<img width="900" alt="image" src="https://github.com/user-attachments/assets/67017072-4698-423a-98b3-b0c3893e6d97" />

des `current_state` Knoten hat
- zwei Ausgänge 
- einen für "Bedingung ist WAHR" (oben)
- einen für "Bedingung ist "FALSCH"(unten)

ontop
- an den unteren Ausgang noch einen Debug-Knoten hängen 

<img width="900" height="250" alt="image" src="https://github.com/user-attachments/assets/d9c35686-6748-47a4-965d-195977b66053" />





Wie kann man Nachrichten versenden, die vielleicht über Ausnahmesituationen informieren

<img width="900" alt="image" src="https://github.com/user-attachments/assets/ea686cec-fd90-4f28-8cce-a9106a0cf7dd" />

## die Benachrichtigung 

Wir nutzten wieder einen `action-Knoten` und ziehen diesen in den Arbeitsbereich und verknüpfen den wie gezeigt.

Wir wählen nun die **Aktion** aus, siehe Bild.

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

## Methode

Woher wissen wir aber nun, welche Daten in welchem Format zu übergeben sind und was da einzutragen ist? Wir schauen uns den Konfigurationsdialog nochmal genauer an.

- zu vielen Aktionen gibt es eine **Hilfestellung** (siehe 2 im Bild)
- oft gibt es ein **load example** (siehe 1 im Bild)
- das **Example** wird oben im Feld data (siehe 3 im Bild) angezeigt und daran kann man sich dann orientieren
- wenn man in den gezeigten String/Example noch `{{payload}`} einfügt, dann übernimmt man den zugelieferten Wert aus dem vorherigen Knoten


<img width="900" alt="image" src="https://github.com/user-attachments/assets/3bb763b0-3bb5-4161-a517-a3f629a030ed" />

## Ergebnis

Nach einem Deploy und Start des Flows über den Inject Node sollte in der linken Spalte eine Benachrichtigung eingehen.

Wir schauen nochmal auf den Nachrichtenaufbau und vergleiche das mit der Nachricht in der linken Seitenleiste von HA.

`{"message":"SOC {{payload}}%","title":"Zustand"}`

<img width="900" alt="image" src="https://github.com/user-attachments/assets/f8bc22da-6fc3-46e9-91d9-475c918ef8bb" />


Wir haben Daten gelesen (mit der **current-state** event-Node)

Nun wollen wir Daten schreiben (mit der **action**-Node)

Wir nutzen den bestehenden Testflow und erweitern diesen.
- Wir lesen den SoC aus (wie bisher)
- Wir setzen einen Sensor auf den Wert "On".

(Hier gehts erstmal nur ums technische, nicht fachliche sinnvoll)

## mein erster Helfer in HA

Zunächst legen wir uns eine Helfer-Entität an.

Ein Helfer ist eine Entität (oder Sensor), den wir selbst verwalten in HA und die nicht durch ein Gerät oder eine Integration zur Verfügung gestellt wird.

Folgt den Schritten auf dem Bild und legt einen Helfer an, den den Namen __batterie_kritisch__ trägt und ein __Boolean__ ist.
Der Einstieg erfolgt über **Einstellungen => Geräte&Dienste**

Nach Abschluss existiert:  `input_boolean.batterie_kritisch`


<img width="900" alt="image" src="https://github.com/user-attachments/assets/5a8b4b96-9f93-421f-a98b-557027034012" />


## Die Action Node

- Zieht einen action Knoten in den Editorbereich zu unserem bisherigen Testflow

<img width="600" alt="image" src="https://github.com/user-attachments/assets/646c031d-050b-43df-a18e-ebe16f0f17b5" />

- ein rotes Dreieck zeigt: noch nicht konfiguriert oder Fehler
- mit einem Doppelklick auf den Knoten öffnen wie den Konfigurationsdialog
- Wir wählen eine Aktion: `input_boolean.turn_on` (1)
- Wir suchen die Entität aus der Entitätsliste, unseren `input_boolean.batterie_kritisch` (2)(3)


<img width="600" alt="image" src="https://github.com/user-attachments/assets/a281a166-d256-4051-9aa1-c47125848692" />

- Deploy nicht vergessen

Was macht der Knoten?

- Die action `input_boolean.turn_on` setzt den Sensor `input_boolean.batterie_kritisch` auf "on"
- 
## Kontrollübung

- Ergänzt den FLow um einen weiteren current-state-Knoten (der gleiche Node wie für das Auslesen des SoC)
- Lest in diesem Knoten den `input_boolean.batterie_kritisch` aus
- Deploy
- Flow starten (durch Klick) auf den Inject Button

Wenn alles richtig gemacht wurde, dann 
- wurde der SoC ausgelesen (im Bild 54%)
- wurde der `input_boolean.turn_on` ausgeführt erfolgreich 
- wurde Batterie_kritisch ausgelesen und zeigt den Status `on at Mar 6 21:45`

<img width="600" alt="image" src="https://github.com/user-attachments/assets/8c2b117a-d4d0-4c3d-9a21-8ac7fa29b22a" />



Wir haben Daten gelesen (mit der **current-state** event-Node)

Nun wollen wir Daten schreiben (mit der **action**-Node)

Wir nutzen den bestehenden Testflow und erweitern diesen.
- Wir lesen den SoC aus (wie bisher)
- Wir legen einen Helfer an in HA
- Wir setzen den Helfer-Sensor auf den Wert "On".

(Hier gehts erstmal nur ums technische, nicht fachliche sinnvoll)

## mein erster Helfer in HA

In Home Assistant sind **Helfer (Helpers)** interne Hilfs-Entitäten, mit denen du Zustände, Werte oder Steuerlogik speichern und verwenden kannst – ohne ein echtes Gerät zu benötigen. Sie werden häufig in Automationen, Skripten oder in Node-RED-Flows genutzt.

Mehr zu Helfern und deren Aktionen: siehe weiter unten.

**Folgt den Schritten** auf dem Bild und legt einen **Helfer** an, der den Namen __batterie_kritisch__ trägt und ein __Boolean__ ist.
Der Einstieg erfolgt über **Einstellungen => Geräte&Dienste** => **Helfer**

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

## Mehr Wissen rund um Helfer und Aktionen

Helfer und Aktionen haben eine enge Verbindung. Es gibt keine generischen Aktionen. Die folgende Tabelle zeigt eine Auswahl



Helper | Domain | Wichtige Actions
-- | -- | --
Toggle Helper | **input_boolean** | **turn_on**, turn_off, toggle
Number Helper | input_number | set_value, increment, decrement
Text Helper | input_text | set_value
Select Helper | input_select | select_option, select_next, select_previous, set_options
Date/Time Helper | input_datetime | set_datetime
Button Helper | input_button | press
Counter Helper | counter | increment, decrement, reset, set_value
Timer Helper | timer | start, pause, cancel, finish, reload
Scene Helper | scene | turn_on, reload
Group Helper | group | turn_on, turn_off, toggle (abhängig vom Typ)

In NodeRed setzen sich die Aktionen aus Domain und Action zusammen:
- input_boolean.turn_on
- input.number.set_value
- usw.


## Kontrollübung

- Welche Aktionen sind möglich für einen Helfer mit dem Typ `input_button` (Richtig: input_button.press)
- Ergänzt den Flow um einen weiteren **current-state-Knoten** (der gleiche Node wie für das Auslesen des SoC)
- Lest in diesem Knoten den `input_boolean.batterie_kritisch` aus
- Deploy
- Flow starten (durch Klick) auf den Inject Button

Wenn alles richtig gemacht wurde, dann 
- wurde der SoC ausgelesen (im Bild 54%)
- wurde der `input_boolean.turn_on` ausgeführt erfolgreich 
- wurde Batterie_kritisch ausgelesen und zeigt den Status `on at Mar 6 21:45`

<img width="600" alt="image" src="https://github.com/user-attachments/assets/8c2b117a-d4d0-4c3d-9a21-8ac7fa29b22a" />

Übt gleich nochmal den Import des FLows

```
[
    {
        "id": "dad5abc90f3c5c4d",
        "type": "tab",
        "label": "Flow 1",
        "disabled": false,
        "info": "",
        "env": []
    },
    {
        "id": "16a122427d326988",
        "type": "inject",
        "z": "dad5abc90f3c5c4d",
        "name": "",
        "props": [
            {
                "p": "payload"
            },
            {
                "p": "topic",
                "vt": "str"
            }
        ],
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "topic": "",
        "payload": "",
        "payloadType": "date",
        "x": 160,
        "y": 220,
        "wires": [
            [
                "95b5f60814d6384b"
            ]
        ]
    },
    {
        "id": "95b5f60814d6384b",
        "type": "api-current-state",
        "z": "dad5abc90f3c5c4d",
        "name": "SoC",
        "server": "285afb99.5208c4",
        "version": 3,
        "outputs": 1,
        "halt_if": "",
        "halt_if_type": "str",
        "halt_if_compare": "is",
        "entity_id": "sensor.solarherwegh_electric_level",
        "state_type": "str",
        "blockInputOverrides": true,
        "outputProperties": [
            {
                "property": "payload",
                "propertyType": "msg",
                "value": "string",
                "valueType": "entityState"
            },
            {
                "property": "data",
                "propertyType": "msg",
                "value": "",
                "valueType": "entity"
            }
        ],
        "for": "0",
        "forType": "num",
        "forUnits": "minutes",
        "override_topic": false,
        "state_location": "payload",
        "override_payload": "msg",
        "entity_location": "data",
        "override_data": "msg",
        "x": 330,
        "y": 220,
        "wires": [
            [
                "ad31d22f6d523caa",
                "c5109e7b99b9e6a2"
            ]
        ]
    },
    {
        "id": "ad31d22f6d523caa",
        "type": "debug",
        "z": "dad5abc90f3c5c4d",
        "name": "debug 5",
        "active": true,
        "tosidebar": true,
        "console": false,
        "tostatus": true,
        "complete": "true",
        "targetType": "full",
        "statusVal": "payload",
        "statusType": "auto",
        "x": 500,
        "y": 180,
        "wires": []
    },
    {
        "id": "c5109e7b99b9e6a2",
        "type": "api-call-service",
        "z": "dad5abc90f3c5c4d",
        "name": "",
        "server": "285afb99.5208c4",
        "version": 7,
        "debugenabled": false,
        "action": "input_boolean.turn_on",
        "floorId": [],
        "areaId": [],
        "deviceId": [],
        "entityId": [
            "input_boolean.batterie_kritisch"
        ],
        "labelId": [],
        "data": "",
        "dataType": "jsonata",
        "mergeContext": "",
        "mustacheAltTags": false,
        "outputProperties": [],
        "queue": "none",
        "blockInputOverrides": true,
        "domain": "input_boolean",
        "service": "turn_on",
        "x": 540,
        "y": 260,
        "wires": [
            [
                "d2c428ab2c780ab7"
            ]
        ]
    },
    {
        "id": "d2c428ab2c780ab7",
        "type": "api-current-state",
        "z": "dad5abc90f3c5c4d",
        "name": "Batterie_kritisch auslesen",
        "server": "285afb99.5208c4",
        "version": 3,
        "outputs": 1,
        "halt_if": "",
        "halt_if_type": "str",
        "halt_if_compare": "is",
        "entity_id": "input_boolean.batterie_kritisch",
        "state_type": "str",
        "blockInputOverrides": true,
        "outputProperties": [
            {
                "property": "payload",
                "propertyType": "msg",
                "value": "string",
                "valueType": "entityState"
            },
            {
                "property": "data",
                "propertyType": "msg",
                "value": "",
                "valueType": "entity"
            }
        ],
        "for": "0",
        "forType": "num",
        "forUnits": "minutes",
        "override_topic": false,
        "state_location": "payload",
        "override_payload": "msg",
        "entity_location": "data",
        "override_data": "msg",
        "x": 790,
        "y": 240,
        "wires": [
            []
        ]
    },
    {
        "id": "285afb99.5208c4",
        "type": "server",
        "name": "Home Assistant",
        "addon": true,
        "rejectUnauthorizedCerts": true,
        "ha_boolean": "",
        "connectionDelay": false,
        "cacheJson": false,
        "heartbeat": false,
        "heartbeatInterval": "",
        "statusSeparator": "",
        "enableGlobalContextStore": false
    },
    {
        "id": "bae944351e9f439a",
        "type": "global-config",
        "env": [],
        "modules": {
            "node-red-contrib-home-assistant-websocket": "0.80.3"
        }
    }
]
```


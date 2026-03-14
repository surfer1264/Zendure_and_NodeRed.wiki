Bisher haben wir 

- einen Sensor (den Batterieladezustand) ausgelesen
- einen Helfer angelegt (`Batterie_kritisch`)
- den Helfer mit einer Aktion `input_boolean.turn_on` auf den Wert "on" gesetzt

Nächster Teil der Übung:
Der Helfer `Batterie_kritisch` soll nur auf "on"  gesetzt werden, **wenn der Batterieladezustand kleiner "WERT" ist** (z.B. kleiner 10%)

## current-state Knoten kann Entscheidungen treffen 

Wir ändern in unserem Testflow in der Konfiguration des `current_state` Knoten (um den SoC abzuholen) zwei Dinge (siehe Bild)

- if state < 10
- msg.payload wird als "number" (Zahl) weitergegeben

<img width="900" alt="image" src="https://github.com/user-attachments/assets/67017072-4698-423a-98b3-b0c3893e6d97" />

des `current_state` Knoten hat nun
- zwei Ausgänge 
- einen für "Bedingung ist WAHR" (oben)
- einen für "Bedingung ist FALSCH"(unten)

ontop
- hängen wir an den unteren Ausgang noch einen Debug-Knoten ran

<img width="900" height="250" alt="image" src="https://github.com/user-attachments/assets/d9c35686-6748-47a4-965d-195977b66053" />


Wir starten den FLow und schauen auf das Ergebnis im Debug-Register

<img width="900" alt="image" src="https://github.com/user-attachments/assets/5448e7a5-41ad-416c-b2f5-275277e0d0a0" />

- (1) im  Beispiel liefert der Knoten 100 (Akku gerade voll), voran gestellt ein rotes Karo, ROT steht für "die Bedingung kleiner 10 ist" NICHT WAHR, es wird also der untere Ausgang desKnotens benutzt (der `debug 6` wird angesteuert)
- (2) der Debug-Knoten `debug 6` zeigt die 100 (den Wert des SoC)
- (3) im Debug-Register sieht man die Nachricht mit der payload: 100 und nicht mit der payload: "100" 
- 100 oder "100" macht einen Unterschied, wenn man den Wert weiter verarbeiten will
  - 100 (numerisch)
  - "100" (String)


## Kontrollfrage

- Wie beeinflusse ich, ob der Wert eines Sensors als **String** oder als **Zahl** weitergegeben wird?
- Wie lege ich in einem State-Knoten eine Bedingung an? Ändert die Bedingung von "<" in "<="

## Der Flow als Code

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
        "outputs": 2,
        "halt_if": "10",
        "halt_if_type": "num",
        "halt_if_compare": "lt",
        "entity_id": "sensor.solarherwegh_electric_level",
        "state_type": "str",
        "blockInputOverrides": true,
        "outputProperties": [
            {
                "property": "payload",
                "propertyType": "msg",
                "value": "number",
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
            ],
            [
                "495c305368a3b476"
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
        "y": 160,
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
        "x": 560,
        "y": 220,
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
        "name": "",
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
        "x": 850,
        "y": 180,
        "wires": [
            []
        ]
    },
    {
        "id": "495c305368a3b476",
        "type": "debug",
        "z": "dad5abc90f3c5c4d",
        "name": "debug 6",
        "active": true,
        "tosidebar": true,
        "console": false,
        "tostatus": true,
        "complete": "true",
        "targetType": "full",
        "statusVal": "payload",
        "statusType": "auto",
        "x": 500,
        "y": 280,
        "wires": []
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
        "id": "a8d81205a9d7e1ad",
        "type": "global-config",
        "env": [],
        "modules": {
            "node-red-contrib-home-assistant-websocket": "0.80.3"
        }
    }
]
```




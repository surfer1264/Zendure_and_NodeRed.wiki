NodeRed speichert seine Flows nicht in Einzeldateien ab, sondern in exakt einer Datei mit dem Namen _flows.json_.

Möchte man Flows mit der Community austauschen nutzt man daher Import/Export-Funktionen im HA Editor.

## Export von Flows

Rechts oben findet man im Editor das Burger-Menü (die drei Striche). Dort findet man die Export-Funktion:

<img width="900" alt="image" src="https://github.com/user-attachments/assets/8d628b31-ade8-4ba8-b00e-a85472373475" />

Hier können wir wählen, ob wir alle oder den aktuellen Flow exportieren wollen, und ob wir ihn in die Zwischenablage kopieren oder gleich downloaden.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/51375a76-0a18-46f1-990e-3470abe48e31" />

Das Ergebnis unserer bisherigen Übung sieht dann so aus, dies ist der Code der drei Nodes, wie oben abgebildet:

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
                "ad31d22f6d523caa"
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
        "complete": "payload",
        "targetType": "msg",
        "statusVal": "payload",
        "statusType": "auto",
        "x": 500,
        "y": 220,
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
        "id": "19caf446f2492e16",
        "type": "global-config",
        "env": [],
        "modules": {
            "node-red-contrib-home-assistant-websocket": "0.80.3"
        }
    }
]
```

## Import

Der Import erfolgt über fast den gleichen Weg. Öffnet rechts oben das Kontextmenü. Wählt **Import** Die Importfunktion ist selbsterklärend.

- Flow aus der Zwischenablage einfügen (z.B: nach Copy eines Flows von der Community - GitHub&Co)
- Flow aus dem Dateisystem hochladen
- Flowroutinen in den aktuellen Flow laden, oder einen neuen FLow anlegen 


<img width="900" alt="image" src="https://github.com/user-attachments/assets/55062791-5826-400d-a989-00e8a941b90c" />

## Kontrollübung

1. Exportiere Deinen Code des ersten Testflows
2. Importiere den Flow in einen neuen Flow-Tab

# Der Start 

Ihr startet NodeRed über die linke Seitenleiste.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/db9718a4-c8b1-4514-9389-f35cfa6fd122" />

# Das Grundkonzept 

Home Assistent ist ein ereignisorientiertes System. Ständig werden
- Daten erzeugt
- ändern sich Daten
- ändern sich Zustände

Zusammengefasst sind das **"Ereignisse"** (in Node Red: **Events**), die auf einen Event-Bus geworfen werden.
Mit NodeRed "fängt" man diese **Events** auf und verarbeitet diese in geeigneter Art und Weise.


# Der Editor

## Die Nodes Palette

- Hier befinden sich die Elemente mit denen Flows gebaut werden können. 
- Flows bestehen aus Codeblöcken, die in NodeRed "**Nodes**" genannt werden.
- Die Nodes wählt man aus einer Palette aus. Diese werden einfach mit Drag und Drop in das Editorfenster gezogen.

<img width="180" height="514" alt="image" src="https://github.com/user-attachments/assets/1a5e9ff7-f396-4d8e-bd39-eac7ae95d796" />


##  Deploy / Speichern

**Wichtig:**

Es gibt keinen klassischen Speicherdialog.
Wann immer ihr an Flows arbeitet muss der letzte Schritt ein **Übernehmen/Deploy** sein. Hiermit wird
- der Flow gespeichert (in der zentralen _flows.json_)
- und ablauffähig im HomeAssistent hinterlegt 
- Flows sind nach einem Deploy sofort aktiv.

Speichern erfolgt übern den **roten Deploy-Button** (rechts oben)

<img width="900" alt="image" src="https://github.com/user-attachments/assets/a36d5a90-d35f-4959-aaea-68142bcb9a11" />


## Debug

Um eine Testbarkeit sicherzustellen, gibt es ein **Debug-Register**.

Um dieses Debug-Register zu sehen muss man die **rechte Seitenleiste** einblenden (aufziehen, siehe Pfeil) 

Dort findet man das **Debug-Register** (und weitere).

Im Debug-Register kann man die Ausgaben der **Debug-Nodes** (später mehr) sehen oder Ausgaben und Fehlernachrichten.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/e04224e4-7fe6-469a-892e-1edcbcbf09b1" />

## Kontrollfrage

1. Wo befindet sich die Node-Palette (in der linken Seitenleiste des NodeRed-Editors)
2. Wie spiechert man einen Flow? (rechts oben Übernahme (deploy))
3. Wo befindet sich das Debug-Register? (in der rechten Seitenleiste des NodeRed-Editors)
4. Wo sieht man die Ausgaben der Debug-Knoten oder Fehlermeldungen? (im Debug-Register)
5. Wie öffnet man die rechte Seitenleiste? (mit der Maus am Rand des Fensters aufziehen) 



<img width="900" alt="image" src="https://github.com/user-attachments/assets/b9f2a2f9-a359-404d-b839-1bba5bc00ac7" />



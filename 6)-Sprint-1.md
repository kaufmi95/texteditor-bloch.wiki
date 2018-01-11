## a) Taskliste

| Zeitaufwand | User Story |
|-|-|
| 20 Minuten | Als Benutzer möchte ich auf 3 Panels zugreifen können um eine bessere Übersicht zu haben.|
| 20 Minuten | Als Benutzer möchte ich die Copy/Paste/Cut – Befehle gut positioniert in der obersten Leiste haben um effizient arbeiten zu können.|
| 20 Minuten | Als Benutzer möchte ich die Undo/Redo – Funktionen gut positioniert in der obersten Leiste haben um effizient arbeiten zu können.|

### Tasks:
User Story 1:
* Einfügen eines neuen JPanel bei den beiden vorhandenen Panels.

User Story 2:
* Die Buttons Copy/Paste und Cut in das neue JPanel einfügen.

User Story 3:
* Die Buttons Undo/Redo in das neue JPanel einfügen.


## b) Anreicherung der User-Stories

User Story 1:   
Programm in 3 Panels unterteilt in denen die Funktionen untergebracht sind.   

User Story 2:   
Gut Positioniert heisst, dass sie nebeneinander stehen und jede Funktion, Copy und Paste, sein eigenes Kästchen hat. Gewählt können die beiden Funktionen nur per Mausklick.   

User Story 3:   
Gut Positioniert heisst, dass sie nebeneinander stehen und jede Funktion, Undo und Redo, sein eigenes Kästchen hat. Gewählt können die beiden Funktionen nur per Mausklick.

## c) Dokumentation wichtiger Code Snippets

`//1 Aufbaustufe`
 
`JPanel panel1 = new JPanel(new FlowLayout(FlowLayout.LEFT));`

`panel1.add(cutButton);`

`panel1.add(copyButton);`

`panel1.add(pasteButton);`

`panel1.add(Box.createHorizontalStrut(50));`

`panel1.add(undoButton); `

`panel1.add(redoButton);`


Es wurde zusätzlich zu den zwei ersten Panels ein Drittes erstellt (Panel 1). 
Zudem wurden alle benötigten Buttons hinzugefügt und die Abstände angepasst.

## d) Testfälle

Verteilen sich alle Buttons auf drei Panels?  

Befindet sich die Copy-, Pastebuttons und die Undo-, Redobuttons auf dem obersten Panel?  

Sind sie durch grössere Abstände gekennzeichnet?
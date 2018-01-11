## a) Taskliste

| Zeitaufwand | User Story |
|-|-|
| 15 Minuten | Als Benutzer möchte ich in den vorhandenen Kategorien die dazugehörigen Befehle vorfinden um schnell darauf zugreifen zu können.|
| 45 Minuten | Als Benutzer möchte ich unterstützende Bilder auf den Befehlen vorfinden um einen direkt visuellen Zusammenhang zu haben. |

### Tasks:
User Story 5:
* Befehle im Code identifizieren. (10 Minuten)
* Position neu erstellen. (5 Minuten)

User Story 6:
* Zu jedem Befehl ein passendes Bild recherchieren. (10 Minuten)
* Textfelder umwandeln in Bilder. (35 Minuten)

## b) Anreicherung der User-Stories

User Story 5:   
Alle Buttons sind linksbündig unter der Kategorie positioniert.
   
Unter Schriftart stehen folgende Funktionsbuttons:   
* Textart, Textgrösse, Zentrierung, fett, kursiv, unterstrichen und Farbe

Unter Einfügen stehen folgende Funktionsbuttons:   
* Picture Insurt, Picture Delete, Bullets Insert, Bullets Remove, Numbers Insert und Numbers Remove


User Story 6:   
Anstelle der schriftlichen Befehlen befindnen sich Bilder. Diese Bilder representieren bildlich die Befehle.   
Beispiel: Cut-Funktion --> Schere

## c) Dokumentation wichtiger Code Snippets
   

Kategorien wurden in zwei Teile gegliedert.   
1. Teil:     
   
 
`JPanel panel2 = new JPanel(new FlowLayout(FlowLayout.LEFT));`   
   

`panel2.add(insertPictureButton);`   
   

`panel2.add(deletePictureButton)`   
   

2. Teil:     
 
Wird durch horizontalen Abstand getrennt.    
   

`panel2.add(Box.createHorizontalStrut(75));`   

`panel2.add(textAlignComboBox__);`   

`panel2.add(fontSizeComboBox__);`   

`panel2.add(fontFamilyComboBox__);	`
   
Wird für restliche Buttons wiederholt.   
   
User Story 6 konnte zeitlich nicht realisiert werden.

## d) Testfälle

Sind die Befehle der Kategorien Schriftart und Einfügen ersichtlich?   

Kann ich auf die Befehle zugreifen bzw. die Buttons bedienen?
## a) Taskliste

| Zeitaufwand | User Story |
|-|-|
| 60 Minuten | Als Benutzer möchte ich die Kategorien Schriftart und Einfügen haben um Befehle schneller zu finden.|

### Tasks:
User Story 4:
* Zusätzliches JPanel mit den überschriften erstellen. (15 Minuten)
* Beide Überschriften im JPanel erstellen. (35 Minuten)
* Schriftart und Schriftgrösse ändern (10 Minuten)

## b) Anreicherung der User-Stories

User Story 4:   
Es erscheinen die zwei Kategorien Schriftart und Einfügen über den entsprechenden Buttons. Zu dem besitzen die zwei Kategorien eine andere Schriftart als die Buttons.   
   
## c) Dokumentation wichtiger Code Snippets

Jpanel erstellen:   
		`//2. Ausbaustufe`
		`JPanel titel = new JPanel(new FlowLayout(FlowLayout.LEFT));`
        `JPanel panel = new JPanel();`
        `JLabel gruppe1 = new JLabel("Einfügen");`
        `JLabel gruppe2 = new JLabel("Schriftart");`
        `Font font = new Font("Arial Hebrew", Font.BOLD,10);`
        `gruppe1.setFont(font);`
        `gruppe2.setFont(font);`
        `titel.add(Box.createHorizontalStrut(20));`
        `titel.add(gruppe1);`
        `titel.add(Box.createHorizontalStrut(240));`
        `titel.add(gruppe2);`
   
Änderung der Schriftart und Schriftgrösse:   
` Font font = new Font("Arial Hebrew", Font.BOLD,10)`

## d) Testfälle

Sind die zwei Kategorien (Schriftart und Einfügen) ersichtlich?
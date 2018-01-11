## Checkout

Als erstes muss das Maven-Projekt von GitHub heruntergeladen und in Eclipse importiert werden.

File>Import>Maven>Check out Maven projects from SCM

Im Fenster wird als SCM-Quelle nun git gewählt. und den Link zum Projekt eingefügt (entweder direkt copy-paste aus dem Browser, oder durch click auf das Feld "Clone or download".

Klicken Sie "Finish".

Das Projekt wird nun in Ihren Workspace heruntergeladen.

## Terminal

`mvn install`

installiert das komplette Programm in den Ordner: .../team-04-watch/target

`java -jar target/team-04-watch-0.0.1-SNAPSHOT.jar`

startet das Programm.
# NoLimits Wiki
Das offizielle Wiki für den NoLimits Bot!
***
## **Generelle Informationen:**
1. Prefix: "#"
2. Anzahl an Developern: 1
3. Anzahl an Befehlen: 2
4: Anzahl an Klassen: 3
***
## **Funktionen des Bots:**
### Role-Check:
Mit dem Befehl `#role-check [Rolle] [User (optional)]` können Benutzer überprüfen ob jemand, wenn kein anderer Benutzer angegeben ist sich selber, eine bestimmte im Command erwähnte Rolle hat!

### Embed:
Der `#embed [Argumente]`-Command wird verwendet um eingebettete Nachrichten zu versenden, unabhängig vom Inhalt. Es muss lediglich ein Textfeld versendet werden.

Folgende Regeln gibt es bei den Argumenten:
1. Jedes Argument wird mit einem `$` von den Anderen getrennt. Dabei darf kein Leerzeichen hinter dem Zeichen und dem neuen Argument entstehen.
2. Im Argument werden einzelne Teile erneut mit `;` unterteilt. Diese erneut mit `§`.

Folgende Argumente gibt es:
* `-t` für den Titel
* `-d` für die Beschreibung
* `-o` für die Fußzeile
* `-i` für das Bild
* `-n` für das Thumbnail
* `-f` für die Textfelder
* `-m` entscheidet ob die Textfelder möglichst in einer Linie nebeneinander (True), oder übereinander (False)gesendet werden sollen.

Zu den Textfeldern:
* Nach dem anfänglichen `$-f` kommt zunächst der Titel des 1. Textfeldes, dann, mit `§` getrennt, der Text des Feldes und, bei Bedarf, nach einem `;` dann der Titel des 2. Textfeldes usw.
* WICHTIG: Ein Textfeld MUSS immer Titel und Text haben! Ansonsten könnte es zu Fehlern kommen!

Beispielcommand (Ergebnis unten):
* #embed @(User(optional, ansonsten man selber)$-t (Titel)$-d (Beschreibung$-f (1. Titel)§(1. Text); (2. Titel)§(2. Text) $-i (URL des Bildes)$-o (Fußzeilentext)$-m (True/False)

![Not Found](https://i.ibb.co/7WcBN7n/Bild-2021-06-16-131154.png)

Anmerkungen:
* Wenn man ein eigenes Bild in die Nachricht implementieren will, gibt es im Internet genug Seiten, die das Hochladen von Bildern anbieten, sodass man diese dann per Link/URL abrufen kann! Eine Seite ist [hier](https://de.imgbb.com) verlinkt.

### Role-Sorter:
(Noch nicht implementiert)
***
## **Developer:**
- Gregor7008

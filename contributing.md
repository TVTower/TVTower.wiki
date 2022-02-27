# Lokalisierung

Die Lokalisierung der Spieloberfläche erfolgt aufgeteilt nach Themengebieten in `res/lang/...`.
In jedem Themen-Unterverzeichnis gibt es pro Sprache eine txt-Datei mit Schlüssel-Wert-Paaren für die Übersetzung.
Die Dateien sind **UTF-8-kodiert**, was wichtig für die korrekte Anzeige im Programm ist.

Alle Dateien zu einem Thema haben denselben Aufbau, d.h. in Zeile 9 befindet sich für alle Sprachen derselbe Schlüssel, was das Nebeneinanderlegen der Daten für Übersetzungen einfach macht.
Fehlende Einträge sind erkennbar an einem einfachen Doppelkreuz (`#`) am Anfang der Zeile

(Die Lokalisierung von Filmen etc. erfolgt unmittelbar in den Datenbankdateien in `res/database/Default/...`.
Dokumentation des Datenbankformats https://github.com/TVTower/Documentation/blob/master/database_de/main.md)

Variablen, die durch das Programm ersetzt werden, sind durch umschließende Prozentzeichen gekennzeichnet (z.B. `%PLAYERNAME%`), `\n` symbolisiert einen Zeilenumbruch und `|b|...|/b|` Fettdruck.

## Ergänzen/Korrekturlesen einer bereits existierenden Sprache

Für die Bestandssprachen sind alle Dateien vorhanden.
Man kann eine Datei einfach Zeile für Zeile durchgehen, Fehler beheben, fehlende Texte ergänzen (dabei `#` am Zeilenanfang entfernen).

## neue Sprache ergänzen

Um eine neue Sprache zu ergänzen kopiert man die Dateien der Ausgangssprache der Übersetzung und ändert das Sprach-Kürzel im Dateinamen (z.B. von `_de.txt` nach `_jp.txt`).
Dann kann man Zeile für Zeile übersetzen.
Werte, die man auslässt, sollten auskommentiert werden (`#` an den Zeilenanfang), damit fehlende Übersetzungen später schneller zu finden sind.

Die Sprache kann auf dem Startbildschirm des Spiels ausgewählt werden.
Damit dort die passende Flagge zur Sprache erscheint, muss man noch die Konfiguration für die Flaggen ergänzen:

* Grafikdatei der Flagge von `res/gui/flags/currently_unused` nach `res/gui/flags` verschieben
* Eintrag in `res/config/gui_langageflags.xml` analog der bestehenden Einträge ergänzen

Um schnell zu sehen, ob die angepassten Daten verwendet werden und das Vorgehen funktioniert, kann man zunächst den Schlüssel `LOAD_GAME` in Zeile 12 von `res/lang/gen_settings/genSettings_?.txt` anpassen.
Diesen Menüpunkt sieht man unmittelbar bei Spielstart.

# Grafik

## Was wäre schön

* Bilder für alle Räume, die bislang nur ein leeres Zimmer zeigen (Einbau allein durch Konfiguration möglich)
* Bilder für alle Zuschauergruppen (jeweils m/w) (finaler Einbau erfordert auch Programmanpassungen)
* einfache "Animationen" für Zuschauergruppen (Beine schlenkern, Popcorn essen, stricken...) ausdenken (finaler Einbau erfordert auch Programmanpassungen)
* Bilder für Bettys Stimmung (neutral, freundlich, übellaunig) (Einbau erfordert auch Programmanpassungen)
* (Bilder für alle Programmgenre; alternative Bilder je nach Qualität der Sendung?)
* "Gewonnen"-Bild; wenn es mal ein Spielziel (Betty 100%, Image 90% nach 35 Tage) geben sollte...

## Räume

Die verwendeten Bilder für die Räume sind in `config/rooms.xml` konfiguriert.
Im oberen Bereich der Datei definiert man die Resource (`<image name="screen...`).
Weiter hinten wird dann dieser Name für einen Raum referenziert (z.B. `<room name="laundry" owner="0" screen="screen_emptyroom"...`).
Alle Räume, die derzeit `screen_emptyroom` nutzen, sollten ein eigenes Bild bekommen.

Testen des Einbindens einer eigenen Grafik
* erkennbare Bilddatei in das passende Verzeichnis legen
* für diese Datei einen `image`-Eintrag mit eindeutigem Namen erstellen
* diesen Namen als `screen` für den gewünschten Raum eintragen
* nach Spielstart in diesen Raum gehen

## Zuschauergruppen

Die aktuell verwendeten Zuschauergruppenbilder sind in `res/gfx/interface/interface_elements.png` enthalten und werden in `config/interface.xml` mit dem Schlüsselpräfix `gfx_interface_audience` konfiguriert.
Um eigene Figuren auszuprobieren, kann man zunächst den Arbeitslosen (Bierbüchse) ersetzen.
Der wird nämlich aktuell fast bei jeder Ausstrahlung angezeigt.

# Musik

Die aktuell verwendeten Musikdateien liegen in `res/music` und sind in `config/soundfiles.xml` konfiguriert.
Eigene Dateien können also analog eingebunden werden (oder zunächst die bestehende Musik ersetzen).
Aktuell erfolgt der Wechsel zwischen Musikdateien anhand der Räume, die der Spieler betritt.
Das kann für Räume sinnvoll sein, in denen man sich lange oder selten aufhält (Betty, Büro, Supermarkt).
Passender wäre vielleicht Musik, die z.B. an die Tageszeit/Jahreszeit/Wetter angepasst ist (andere Ideen?).

Variationen/zusätzliche Stimmen wären denkbar, um Spannung auszudrücken
* der Tag geht bald zu Ende und es gibt noch Werbung, die heute fertig ausgestrahlt werden muss
* man droht Pleite zu gehen
* der Boss will einen sehen
* Anschlag hat stattgefunden
* ...

Für die Einbindung solcher Varianten sind Programmänderungen nötig, Ideen und Musikvorschläge könnten aber davon unabhängig schon gesammelt werden.

# Datenbank

Filme, Drehbuchvorlagen, Nachrichten etc. sind in den Datenbankdateien unter `res/database/Default/...` abgelegt.
Das Format ist ausführlich unter https://github.com/TVTower/Documentation/blob/master/database_de/main.md beschrieben.

* Korrekturlesen
* Übersetzung
* zusätzliche Einträge (insb. Drehbuchvorlagen und Nachrichtenketten) oder Ideen dafür
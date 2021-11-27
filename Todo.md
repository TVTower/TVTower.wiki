Die Todos wurden aus der TODO.txt im Repository ins Wiki verschoben und etwas umstrukturiert.
Hier können Ideen gesammelt werden, die noch nicht konkret genug für ein Ticket sind.

# Spielziel/Missionen

* grundsätzlich Spielziel erreichen
* Betty heiraten
* X Millionen Gewinn
* x% der Zuschauer erreichen
* innerhalb von x Tagen ...

# Werbung

* Imageverlust moeglich
* Zeitrahmen
* FSK18
* http://www.gamezworld.de/phpforum/viewtopic.php?pid=84774#p84774
	* Imagenichterreichen = Textmeldung/Warnsymbol bei Werbung und reduzierter Gewinn
	* (Image nur für Bonus wenig interessant? Wenn man ein hohes Image einmal erreicht hat, verliert man es aktuell nicht so schnell wieder; interessanter könnte da schon die Einschaltquote sein, da je nach Tageszeit bei gleicher Zuschauerzahl die Quoten sehr unterschiedlich sind)

# Datenbank/Producer

* (Live-)Events
    * Formel1
    * Konzerte
    * Livemitschnitte von Kulturveranstaltungen
    *
* Englische Übersetzung für alle Programme/Drehbücher
* Serien-Staffeln/Kollektionen: https://www.gamezworld.de/phpforum/viewtopic.php?pid=86043#p86043
    * noch eine Gruppierungsebene für Staffeln Overkill?
    * Unterstützung Collection/Franchise ist separates großes Thema

## Sondersendungen

* Personen generieren (nicht upgradefaehig) ?
* Was aber, wenn keiner die Sendung nutzt - Person dann "umsonst".
* Oder einfach die Sendungsattribute bei Tageswechsel anpassen (alte Sendung aber neue "Werte/Livezeiten")?
* ungenutzte Personen fuer neue Sendungen, und nur wenn keine vorhanden sind, neue generieren
* Optional: "internal"-Drehbuecher - die nur fuer Producer zur Verfuegung stehen. Flag "internal".

Formate:
* Fruehstuecksfernsehen
* Boerse am Morgen / am Mittag
* Sport am Morgen / Mittag / Abend
* Mittagsmagazin
* Nachtmagazin
* 18-Uhr-Hauptnachrichten

## dynamische Zielvorgabe
CustomProduction(script, qualityMin, qualityMax, slope)

eigentliche Qualitaet des Drehbuchs egal, innerhalb der Funktion werden so lange die Werte abgeaendert, bis die Qualitaet "erreicht"wird. Dran denken: Cast auf Produktion hinweisen

oder man kann Produktionen eine Zielvorgabe mitgeben und es passt sie automatisch an?

Option, ob automatisch gewaehlte Schauspieler "upgradefaehig" sein muessen.

ggf. nur bei Producer, damit man unter Kontrolle hat, in welchem Preis/Qualitätssegment das Ergebnis ist (Template vor Produktion manipulieren? dann kann man ja feste Werte mitgeben)

# KI

* sollte auf aktuellen Sammy reagieren (derzeit schon partiell auf Newssammy)
* Eigenproduktion
* Raumanmietung
* Filmauktionen
* Filme verkaufen (Basis durch mcs geschaffen)
* Sendemasten verkaufen
* Raeume kuendigen falls zu teuer
* Berücksichtigung Live/Call-In/Ausstrahlungszeitbeschränkung

# Mehrspielermodus:

* Lockstep
* Events/Aktionen (das, was "ruebergeschickt" wird)

# Spielmechanik

## Senderimage 1

"relativ" (im Sendegebiet) und "absolut" (Bundesweit)
Szenario: 75% Senderimage erfordert 75% absolut. (erfordert wiederum Satelliten, Kabelnetze...)

Anreiz zum Ausbau, aber 100% Image sind ziemlich heftig, insb. wenn das Betty-Image nicht größer als das Senderimage sein kann.
(Image ist maximal Reichweite + x% - wobei man dann auch im frühen Spiel aufpassen muss, also x nicht fest ist, sondern mit der absoluten Reichweite angepasst wird)

## Senderimage 2

Imagegewinne anpassen, Idee Cherry
Damit das ganze aber auch richtig funktioniert, muss ein jeder weiterer
Sendemast das Image wieder herabsetzen - denn man besitzt ja in dem neuen
Gebiet kein Image. Generell sollte es aber nicht auf den Faktor
"alteReichweite / neueReichweite" gekuerzt werden, sondern nur um X Prozent
 diesen Wertes. Es gibt ja auch ein wenig Startsymapathie ("oh hast du schon gehoert, FunTV ist hier bald zu empfangen").

Ich kann gerne von "Zuschauerzahl" auf "relativer Marktanteil" umschwenken (also Marktanteil im eigenen Sendegebiet). Was sagen die anderen dazu?
https://www.gamezworld.de/phpforum/viewtopic.php?pid=87777#p87777

## Startjahrproblematik

Ausgangssituation Sender/Kabelnetz bei Startjahr viel größer als 1985, da dann wesentlich weniger Zuschauer über Antenne angebunden sind.

(DVB-T/Streaming als Kanäle ergänzen?)

## Zuschauerbonus für Serien

* wenn am Vortag ausgestrahlt
* Anzahl bisherig ausgestrahlter Episoden (einmalig pro Episode zaehlen)
* individuelle Modifier fuer Bonieinfluss (timeSlotMod, episodesBroadcastedMod)
https://www.gamezworld.de/phpforum/viewtopic.php?pid=88338#p88338

# UI generell

* Quoten-Statistik erweitern (Orwin)
* Fernsehfamilie-Sprechblasen mit Feedback ("Super!")
* Statistikbildschirme fuer "Top 10 Zuschauer" etc.
* Tooltip mit "i"-Symbol oben links in Senderkarte fuer Details zu Reichweiten der Sender + Anteile gemeinsamer Sendegbiete etc. (Basisidee: Cherry) https://www.gamezworld.de/phpforum/viewtopic.php?pid=86096#p86096
    * Information zu Sendegebiet aller Spieler
* Statistikbildschirm: Bevoelkerungszusammensetzung zeigen. Idee: Cherry https://www.gamezworld.de/phpforum/viewtopic.php?pid=86100#p86100
* Studios durchnummerieren (Studio #2 von Spieler 1)

# schon behoben?

## Sound Kasse

* leiser machen (volume oder direkt den Sound) by WudanTV
* "Einstellungen" im Spiel verfuegbar machen
* Fertiggestellte Produktionen -> Toastmessage braucht Kassengeraeusch und Hinweis, dass XYZ Produktionskosten beglichen wurden.
https://www.youtube.com/watch?v=THhHlHBJudU&feature=youtu.be

## Live-Sendungen

Dieser Teil sollte durch das Live-Flag-Refactoring prinzipiell schon abgearbeitet sein.
Eigentliche Sendungen/Drehbücher/Live-Producer könnten noch umgesetzt werden

* Flag "LIVE_WHEN_IN_TIMEFRAME" einfuehren,  Programm ist live, sobald es innerhalb des Zeitfensters gesendet wird (erlaubt "Luecken", statt taeglicher Ausstrahlung)

* Programmdata fuer Fruehstuecksfernsehen anlegen
    * Erstmal ohne Cast
    * mit BroadcastFlag ALWAYS_LIVE
    * jede Ausstrahlung waere "Live"
* Programmlizenz anlegen
    * Zeitfenster eingrenzen
    * Ausstrahlungslimits einstellen
* jede Ausstrahlung waere "Live-Sendung"
* jede Ausstrahlung senkt aber Aktualitaet!
    * Abnutzungs-Mod anpassen

Eventuell also alle nur "1x ausstrahlbar" (dann lizenz so einstellen, dass nach Abnutzung nicht mehr handelbar/verkaufbar) dafuer aber 10 Episoden anlegen (copy() der Programmedata?)

## Drehbuchtitel auf Einzigartigkeit ueberpruefen

https://www.gamezworld.de/phpforum/viewtopic.php?pid=86005#p86005

Aktuell werden Zahlen angehängt, Optimierung noch möglich (Ticket #458)

## Raummakler Tooltips/Datenblaetter fuer belegte Raeume als Hilfestellung fuer Neuanfaenger

## Werbeprämienberechnung

individuelle Modifier fuer Werbe-Praemien/Profitberechnung (zwei Faktoren in der Berechnung jeweils mit Mod versehen)
https://www.gamezworld.de/phpforum/viewtopic.php?pid=88291#p88291
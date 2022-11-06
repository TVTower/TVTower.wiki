# Vorbemerkung

Für die Version 0.7.2 wurde eine Überarbeitung der KI begonnen, um diese konkurrenzfähiger zu machen.
Beobachtungen zu unterschiedlichen Themengebieten wurden in Tickets zusammengefasst und teilweise bearbeitet.
Die verbliebenen Punkte bzw. grundsätzliche Betrachtungen werden nun hier gesammelt, damit in der Liste der offenen Tickets nur konkrete, tatsächlich umzsetzende Punkte liegen.

An vielen Stellen im KI-Code sind vorgenommene Anpassungen mit TODO gekennzeichnet, damit nochmal eine Prüfung der Umsetzung erfolgen kann.

# Themengebiete

## KI-Framework grundsätzlich

* ggf. Einführung Strategie-Task für koordinierte Budgetverteilung und Prioritätsanalyse; lohnt es sich schon wieder zur Werbeagentur zu gehen...
* Taskunterbrechung ist grundsätzlich möglich; funktioniert sie aber richtig? Würde man es noch rechtzeitig zurück ins Büro schaffen
* Zufallswerte nicht einmalig ermittel (dauerhafter Nachteil, wenn Wert schlecht)

## Budgetplanung

Im ursprünglichen Ansatz weist sich jeder Task einen Budgetfaktor zu, gibt ein benötigtes Investitionsbudget an und kennt seine Fixkosten.
Das verfügbare Geld wird dann unter Berücksichtigung der Fixkosten entsprechend der Faktoren auf alle Tasks verteilt.
Dieser Ansatz hat den Nachteil dass durch die Verteilung des Geldes ggf. weder ein Film gekauft, noch ein Sender gebaut wird, obwohl genug Geld für eins der beiden vorhanden wäre.

(Mein) Plan ist, die Budget-Planung zu zentralisieren (KI-Strategie).
Dort wird dann entschieden, wofür das ganze Geld als nächstes eingesetzt wird.
Auch in diesem Ansatz können unterschiedliche Strategien (Fundusaufbau, Senderausbau) umgesetzt werden.

* berücksichtigen, dass im Laufe des Tages noch Werbeeinnahmen kommen (Geld früher freigeben); z.T. ist das schon dadurch gegeben, dass die Fixkosten über den Tag nur anteilig zurückgehalten werden
* Budget nur für Nachrichten, alles andere sind zentral gesteuerte "Investitionen"?
* Kreditaufnahme als Strategie (ich brauche einen Film, will einen Sender kaufen); Prototyp Kreditneuaufnahme umgesetzt, (wenn alter abbezahlt ist), dadurch schon jetzt mehr Geld für Investitionen auch ohne zentrale Budgetplanung

Nach Version 0.7.2 wurde schon das Investitionsbudget und die Risikorücklage entfernt.
Potentielle Vertragsstrafen werden als Fixkosten berücksichtigt.
Auf diese Weise steht mehr des verfügbaren Geldes für die Einzelbudgets zur Verfügung und wird früher verwendet.

## Sendungsplanung

Eine zentrale erste Anpassung der Sendungsplanung war das Deaktivieren von Infomercials.
Erste Schritte in Richtung Filme erholen lassen sind getan

* kein Programm zweimal im selben Planungslauf planen (Zuschauervorhersage wird falsch sein)
* Risikofaktor reduzieren, wenn Terrorist aktiv ist (Werbeausfall verhindern
* Risikofaktor anhand von Zeit und Genre "lernen"
* Einschaltquote prüfen, schlechte Lizenzen früher abstoßen; Statistik für Genre+Zeit aufbauen
* Filme, die konstant schlecht abschneiden (unabhängig von Qualität) abstoßen
* für Level/Attraktivität für eine Ausstrahlungszeit das Genre berücksichtigen (Statistik über Zuschauerquote bzgl. Genre+Zeit führen)

schwerer umzusetzen (mehr Umbau nötig)

* Programmplanung insb. auch anhand der Werbung, die noch geschafft werden muss (klappt aktuell nicht immer); ggf. rechteitig einen passenden Film kaufen lassen
* erst gutes Prime-Programm festlegen, dann Rest auffüllen
* ggf. zunächst auswählen, welche Filme heute gesendet werden sollen und die dann auf die Slots aufteilen (Problem zu schaffende Werbung)
* Berücksichtigung von Live-Ausstrahlungszeiten, Ausstrahlungszeitbegrenzungen

## Werbebeschaffung

Ein Hauptknackpunkt vor der ersten Anpassung waren Prime-Werbungen, die nicht erfüllt wurden und zu hohen Strafzahlungen geführt haben.
Das wurde durch fest eingebaute Schwellwerte und Bedingungen entschärt.
Langfristig sollte die KI solche "Regeln" selbst finden bzw. die Werte aufgrund eigener Statistiken anpassen.

Wichtig wäre (weiterhin), dass Entscheidungen den aktuellen Filmzustand berücksichtigt (habe ich überhaupt Programme, mit denen die überzähligen Werbeblöcke in den nächsten Tagen erfüllt werden können).

* weniger "schwierige" Werbung mit vielen Blöcken in den Anfangstagen (keine Filme, um weitere Slots zu schaffen) - ignorieren und nächstbeste Alternative nehmen; erste Daten (Anzahl Blocks mit maximaler Aktualität) wären verfügbar
* nicht Anzahl Tage sondern Anzahl möglicher Werbeslots (nach Level der Werbung) als Grundlage nehmen
* keine Verschwendung von Slots, wenn die Werbung gar nicht mehr am selben Tag gesendet werden kann
* wenn Werbung geholt wurde, Schedule-Task höher priorisieren
* wenn man eine Werbung geholt hat, aber noch Requisitions übrig sind, gleich nochmal in die Agentur (aufgefüllt)
* nochmal prüfen, dass nicht zu viel Schrottwerbung geholt wird
* für "untere" Reichweitelevel immer Werbung zur Verfügung haben

## Filmkauf

Eine wichtige erste Umbaumaßnahme war die Berücksichtigung der Filmqualität beim Kauf, d.h. dass nicht vorrangig nach Preis gekauft wurde, wodurch der Fundus eine geringere Durchschnittsqualität hatte.

* grundsätzliches Thema sind die direkt bei Spielstart gekauften Filme, da die einen extrem starken Einfluss auf das gesamte Spiel haben
* nach dem Umbau wird fast immer das gesamte verfügbare Budget verwendet; hier kann und muss wieder zurückgerudert werden (insb. für Spielerbankrott - nicht alles für teure Filme ausgeben)
* bessere Berücksichtigung des Genres beim Kauf (aktuell fest eingebaut)
* Auktionen in ersten Tage vermeiden?
* wenn kein Film gefunden, billigen kaufen, nochmal schauen und billigen wieder verkaufen
* wenn Fundus groß genug, öfter schlechte Filme verkaufen
* ggf. "Notkauf" wenn bestimmte Werbung geschafft werden muss
* noch bessere Koordination (Budgetverteilung/Reichweitelevelerhöhung; Strategietask)
* Status über Filme mit schlechter Einschaltquote führen, diese dann abstoßen

## Senderkauf

Ist schon ziemlich verbessert worden...

* Prüfung unrentabler Antennen; aktuell noch kein Verkauf

## Raumtafel/Terrorist

In der ursprüngliche Fassung, ist die KI zu bestimmten Zeiten gefühlt ständig zur Raumtafel gerannt und hat Änderungen vorgenommen.
Durch die langen Wege zurück ins Büro kam es dann oft zu Werbeausfällen, da die Programmplanung nicht mehr rechtzeitig angepasst werden konnte, was besonders zur Hauptsendezeit sehr teuer ist.

Mittlerweile findet eine Prüfung am Fahrstuhl statt und es wird seltener zur Raumtafel gegangen.
Werbeausfälle werden dadurch aber noch nicht vollständig verhindert.

* Nochmal prüfen: Terrorlevel, bei Nachricht "Terrorist gesichtet"; gerade jetzt könnte nochmal umgehängt werden.
* "Aufräumen" wenn menschlicher Spieler neues Studio freiräumen will
* selbst größeres Studio vorbereiten

## Nachrichten

Ziel der ersten Umbaumaßnahmen war, ständige Änderungen in den Abonnements zu verhindern.
Diese Wechsel kosten viel Geld ohne positive Effekte.
Abgesehen davon gab es bislang keine Anpassungen.

* keine feste Reihenfolge der Kategorien!!
* Wechsellogik weniger fest implementiert und mehr von der KI-Strategie abhängig machen
* Budget eher für Einzelnachrichten, Abonnement=Investition (mit anschließenden Fixkosten)
* Priorisierung der Tageszeit für den Nachrichtenkauf

## Eigenproduktionen

KI-Eigenproduktionen sind ab Version 0.7.4 implementiert.
Minimale Sammy-Berücksichtigung ist eingebaut.
Aktueller Ablauf ist, ein halbwegs passendes Drehbuch zu kaufen, die Planung vorzunehmen und zu produzieren.
In dieser Zeit wird kein weiteres Drehbuch geholt (auch wenn es gerade ein tolles gäbe).

* häufiger zur Drehbuchagentur; Drehbuch kaufen aber noch nicht produzieren; ggf. gegen besseres "tauschen"
* kein Drehbuch gefunden? billiges kaufen und nochmal schauen

## neue Funktionen

* Bettygeschenke
* Studios anmieten
* Sendemastverkauf, wenn Unterhaltskosten zu hoch werden
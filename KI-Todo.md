# Vorbemerkung

Für die Version 0.7.2 wurde eine Überarbeitung der KI begonnen, um diese konkurrenzfähiger zu machen.
Beobachtungen zu unterschiedlichen Themengebieten wurden in Tickets zusammengefasst und teilweise bearbeitet.
Die verbliebenen Punkte bzw. grundsätzliche Betrachtungen werden nun hier gesammelt, damit in der Liste der offenen Tickets nur konkrete, tatsächlich umzsetzende Punkte liegen.

An vielen Stellen im KI-Code sind vorgenommene Anpassungen mit TODO gekennzeichnet, damit nochmal eine Prüfung der Umsetzung erfolgen kann.

# Themengebiete

## KI-Framework grundsätzlich

* Prüfung von Taskunterbrechung. Bsp. ich bin in meiner Büroebene und mein aktueller Task schickt mich zur Raumtafel, die Zeit wechselt auf X:05 und die aktuellen Werbeanforderungen sind nicht erfüllt. Die Neupriorisierung der Tasks sagt, ich sollte die Programmplanung machen. Das soll aber nicht erst passieren, wenn der Raumtafeltask abgeschlossen ist (zweimal Warten auf Fahrstuhl - möglicherweise schon zu spät).

## Budgetplanung

Im ursprünglichen Ansatz weist sich jeder Task einen Budgetfaktor zu, gibt ein benötigtes Investitionsbudget an und kennt seine Fixkosten.
Das verfügbare Geld wird dann unter Berücksichtigung der Fixkosten entsprechend der Faktoren auf alle Tasks verteilt.
Dieser Ansatz hat den Nachteil dass durch die Verteilung des Geldes ggf. weder ein Film gekauft, noch ein Sender gebaut wird, obwohl genug Geld für eins der beiden vorhanden wäre.

(Mein) Plan ist, die Budget-Planung zu zentralisieren (KI-Strategie).
Dort wird dann entschieden, wofür das ganze Geld als nächstes eingesetzt wird.
Auch in diesem Ansatz können unterschiedliche Strategien (Fundusaufbau, Senderausbau) umgesetzt werden.

* berücksichtigen, dass im Laufe des Tages noch Werbeeinnahmen kommen (Geld früher freigeben); z.T. ist das schon dadurch gegeben, dass die Fixkosten über den Tag nur anteilig zurückgehalten werden
* Budget nur für Nachrichten, alles andere sind zentral gesteuerte "Investitionen"?
* bei Schulden zu Beginn des Tages nicht sofort Kredit aufnehmen? Rausschmiss droht ja erst nach 2 Tagen. Erst morgens, wenn man unbedingt Nachrichten braucht.
* Kreditaufnahme als Strategie (ich brauche einen Film, will einen Sender kaufen)
* ggf. mehr Geld für Kreditrückzahlung verwenden (Reduzierung der Fixkosten), wenn man gerade nichts anderes mit dem Geld machen will

Nach Version 0.7.2 wurde schon das Investitionsbudget und die Risikorücklage entfernt.
Potentielle Vertragsstrafen werden als Fixkosten berücksichtigt.
Auf diese Weise steht mehr des verfügbaren Geldes für die Einzelbudgets zur Verfügung und wird früher verwendet.

## Sendungsplanung

Eine zentrale erste Anpassung der Sendungsplanung war das Deaktivieren von Infomercials.
Noch immer werden selbst bei ausreichendem Fundus nicht immer die Filme mit maximaler Aktualität gewählt.
Die stattdessen gesendeten können sich nicht erholen und später noch bessere Ergebnisse liefern.

* (korrekte) Berücksichtigung der Abweichung bei der Zuschauerschätzung für den ersten Block für die Nachfolgeschätzung des zweiten
* wenn ein Programm zweimal am selben Tag geplant wird, berücksichtigt die Zuschauerschätzung nicht den Aktualitätsverlust der ersten Ausstrahlung
* Programmplanung insb. auch anhand der Werbung, die noch geschafft werden muss (klappt aktuell nicht immer); ggf. rechteitig einen passenden Film kaufen lassen
* keine feste "Qualitätslevel" - abhängig von aktuellem Fundus anpassen (#539: 35 Filme, einige 100x gesendet, andere noch nie)
* bei genügend Lizenzen Aktualität erholen lassen - nur "max"-Filme senden
* erst gutes Prime-Programm festlegen, dann Rest auffüllen
* für Level/Attraktivität für eine Ausstrahlungszeit das Genre berücksichtigen (Statistik über Zuschauerquote bzgl. Genre+Zeit führen)
* Filme, die konstant schlecht abschneiden (unabhängig von Qualität) abstoßen
* ggf. zunächst auswählen, welche Filme heute gesendet werden sollen und die dann auf die Slots aufteilen (Problem zu schaffende Werbung)
* Berücksichtigung von Live-Ausstrahlungszeiten, Ausstrahlungszeitbegrenzungen

## Werbebeschaffung

Ein Hauptknackpunkt vor der ersten Anpassung waren Prime-Werbungen, die nicht erfüllt wurden und zu hohen Strafzahlungen geführt haben.
Das wurde durch fest eingebaute Schwellwerte und Bedingungen entschärt.
Langfristig sollte die KI solche "Regeln" selbst finden bzw. die Werte aufgrund eigener Statistiken anpassen.

Wichtig wäre auch, dass Entscheidungen den aktuellen Filmzustand berücksichtigt (habe ich überhaupt Programme, mit denen die überzähligen Werbeblöcke in den nächsten Tagen erfüllt werden können).

* Laufzeit muss "gekürzt" werden, wenn die Werbung gar nicht am selben Tag gesendet werden kann
* wenn Werbung geholt wurde, Schedule-Task höher priorisieren
* wenn man eine Werbung geholt hat, aber noch Requisitions übrig sind, gleich nochmal in die Agentur (aufgefüllt)
* nochmal prüfen, dass nicht zu viel Schrottwerbung geholt wird
* für "untere" Reichweitelevel immer Werbung zur Verfügung haben

## Filmkauf

Eine wichtige erste Umbaumaßnahme war die Berücksichtigung der Filmqualität beim Kauf, d.h. dass nicht vorrangig nach Preis gekauft wurde, wodurch der Fundus eine geringere Durchschnittsqualität hatte.

* nach dem Umbau wird fast immer das gesamte verfügbare Budget verwendet, ggf. kann hier wieder zurückgerudert werden
* bessere Berücksichtigung des Genres beim Kauf (aktuell fest eingebaut)
* ggf. "Notkauf" wenn bestimmte Werbung geschafft werden muss
* noch bessere Koordination (Budgetverteilung/Reichweitelevelerhöhung)
* Bei der Strategie muss berücksichtigt werden, dass für einen Ausbau in ein anderes Bundesland wegen der Lizenzen hohe Rücklagen gebildet werden müssen - aufpassen, dass dann nicht "zu teure" Filme gekauft werden
* Status über Filme mit schlechter Einschaltquote führen, diese dann abstoßen
* Berücksichtiung von Flags (insb. Kultur) bei Kauf und Verkauf

## Senderkauf

Auch bei einer Strategie "Vorrangig Senderausbau" muss der verfügbare Filmfundus berücksichtigt werden, da die laufenden Kosten nur durch Werbeeinnahmen mit ausgestrahlten Programmen bestritten werden können.
Mit jedem Reichweitelevel werden die Programme aber (z.T. erheblich) teurer.

* je nach Ausbau-Prio unterschiedlich hohe Mindestzahlen an Programmen, bevor man in das nächste Level eintreten darf
* keine zwei Käufe direkt hintereinander, da sonst maxReachIncrease nicht hilft einen Levelsprung zu verhindern; alternativ die in Bau befindlichen Sender in die maxReachIncrease-Berechnung einbeziehen
* übertriebenes Hochbieten bei den Auktionen verhindern

## Raumtafel/Terrorist

In der ursprüngliche Fassung, ist die KI zu bestimmten Zeiten gefühlt ständig zur Raumtafel gerannt und hat Änderungen vorgenommen.
Durch die langen Wege zurück ins Büro kam es dann oft zu Werbeausfällen, da die Programmplanung nicht mehr rechtzeitig angepasst werden konnte, was besonders zur Hauptsendezeit sehr teuer ist.
Das wurde in der ersten Anpassung ziemlich drastisch eingeschränkt und muss wieder mehr durch den Character der KI gesteuert werden.

* Prüfung des Raumtafelzustands ist auch am Fahrstuhl möglich; d.h. gehe zunächst zum Fahrstuhl, prüfe die Schilder und entscheide dann, ob zur Raumtafel gegangen werden muss
* Umhängen nicht sofort bei erstem Erhöhen des Terrorlevel.
* Gefühlt ist der KI die Raumtafel egal, wenn die Nachricht "Terrorist unterwegs" kommt. Aber gerade jetzt könnte man noch schnell die Tafel umhängen. Vorher ist es wahrscheinlich, dass die Aktion sinnlos war, weil jemand anderes nach mir nochmal zur Raumtafel geht.
* Rückbau der drastischen "Entpriorisierung" des Tasks

## Nachrichten

Ziel der ersten Umbaumaßnahmen war, ständige Änderungen in den Abonnements zu verhindern.
Diese Wechsel kosten viel Geld ohne positive Effekte.
Abgesehen davon gab es bislang keine Anpassungen.

* keine feste Reihenfolge der Kategorien!! (insb. Kultur könnte für den Kultur-Sammy die Chancen erhöhen)
* Wechsellogik weniger fest implementiert und mehr von der KI-Strategie abhängig machen
* Budget eher für Einzelnachrichten, Abonnement=Investition (mit anschließenden Fixkosten)
* Priorisierung der Tageszeit für den Nachrichtenkauf

## neue Funktionen

* Eigenproduktionen
* Sammy aktiv berücksichtigen
* Bettygeschenke
* Studios anmieten
* Sendemastverkauf, wenn Unterhaltskosten zu hoch werden

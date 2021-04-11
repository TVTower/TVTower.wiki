### Derzeitige Fakten des Spiels
Dieser Bereich soll/kann vorerst dazu dienen, um Fakten des Spiels - wie gewisse dinge Funktionieren etc. - nieder zu schreiben.

#### Auf was ist zu Achten

##### Schön Runden oder auch RoundToBeautiful:

Da ich nun wieder über diese Falle gestolpert bin notiere ich das hier mal.
In TVTower werden die Werte auf Schöne Werte gerundet (wenn aktiviert), dies aber "nicht Mathematisch Korrekt" bzw. nicht so wie ich es erwartet hätte. Es gibt dann Werte auf die man nicht Runden kann.

Zum Beispiel kann man, wenn man ein Werbespot in der *.xml anlegt, keinen Wert Erzeugen der 175.000 mindest Zuschauer ergibt, da ab 100.000 in 10.000er Schritte gerundet wird. (100.000, 110.000 .. 170.000, 180.000)

Um das erneut zu bemerken, habe ich leider mal wieder sinnlos viel Zeit verblämbert :)

Stand 31.05.2015 ~s~
Funktion zu finden in: TVTower/source/basefunctions.bmx

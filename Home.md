#Praktikumsauswertungswiki
## Motivation
Das Praktikum P1 der Physik raubt jedes Jahr vielen Physikstudenten viele Stunden ihrer Zeit. Zumindest die Langweiligen und repititiven Aufgaben sollen durch die Verwendung dieser Library deutlich beschleunigt werden.
## Scope
Der Scope ist es Statistisch einfache aber aufwendige Aufgaben wie das Berechnen von Werten wie Mittelwert und Standardabweichung automatisch berechnen zu lassen. **Es ist nicht dafuer gedacht den Studenten die eigentliche Verstaendnisarbeit abzunehmen** Es soll nach Vollendung auch ein reiches angebot an automatisch generierten LaTeX dokumententeilen wie Tabellen oder Formeln erzeugen koennen.
## Abhaengigkeiten
Diese Software haengt von den ueblichen Verdaechtigen ab es arbeitet in manchen Bereichen auf der Basis von numpy arrays und nutzt Matplotlib zum erstellen von graphen. Es ist bereits in der Lage in Zusammenarbeit mit [kafe](https://github.com/dsavoiu/kafe) lineare regressionen aus den Versuchsdaten zu erzeugen.
## Gebrauch
Es wird empfohlen die Erstellung der einzelnen versuchsabhaengigen Auswertungsprogramme in [Jupyter] (http://jupyter.org/) zu schreiben. Es ist eine Web basierte IDE-artige applikation mit einer [Mathematica](https://www.wolfram.com/mathematica/)-aehnlichen Oberflaeche und voller Matplotlib integration. Daher eignet es sich auch sehr gut fuer anfaenger sich an die Arbeitsweise von Python zu gewoehnen.
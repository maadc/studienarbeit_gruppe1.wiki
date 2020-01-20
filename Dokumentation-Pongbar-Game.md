## Ziel: Pong Bar Game
### Definition of Done: 
* Alle Akzeptanzkriterien eines Issues sind erfüllt
* Der Code ist fertiggestellt und in dem Versionierungssystem Github eingespielt
* Die Dokumentation wurde im Wiki stets aktualisiert
* Coding Guidlines und Standards wurden eingehalten. Wir hatten uns vorher darauf geeinigt mit Vanilla Java Script zu arbeiten. Das hat jeder während des gesamten Projekts eingehalten. 
* Das Spiel ist funktionsfähig
* Es wurden Tests für den geschriebenen Code durchgeführt 

### Definition of Ready:
* Hierbei wurden Kriterien festgelegt, welche an den Product Backlog gestellt werden.
* Es geht darum dass die Qualität und die Vollständigkeit des Product Backlog Items sichergestellt ist.
* Erst wenn für ein Issue ein Akzeptanzkriterium und eine User Story festgelegt wurde und das Issue mit Hilfe der Fibonacci Zahlenreihe geschätzt wurde erhielt es den Status: READY und konnte zur Bearbeitung freigegeben werden.

### Vorbereitungs Sprint 14.10.2019 – 23.10.2019
* Einschätzung der Skillsets der Teammitglieder
* Erstellung eines Storyboards, um das Endprodukt zu veranschaulichen
* Verstehen des Scrum Prozesses
* Festlegen des Projekts: Pongbar Game
* Auseinandersetzung mit Github
* Erstellen der Issues für das Game

### 1.Sprint 23.10.2019 – 06.11.2019
* **Deployment**<br>
Wo kann unser Spiel später aufgerufen werden?<br>
http://sta.schranz.io
* **Festlegen einer Technik**	<br>
Nachdem wir uns die Vor- und Nachteile der verschiedenen Frameworks angesehen haben, haben wir uns dafür entschieden keines der vorgestellten Frameworks für unser Spiel zu verwenden. Wir wollten in unserem Projekt den Fokus darauf legen unsere JavaScript Kenntnisse anzuwenden und zu verbessern.
* **Programmierumgebung festlegen**<br>
Wir haben uns dafür entschieden, Visual Studio Code als Editor für unser Projekt zu verwenden. Damit wir alle auf einer selben Basis beginnen haben wir gemeinsam den Editor auf unseren PCs installiert und Branches angelegt.
* **Entwicklung eines Designspikes** <br> mit Hilfe von HTML und CSS   
* **Ball, Pongbar, Spielfeld, Timer und Zeitanzeige** <br>wurden mit Hilfe von HTML und CSS erstellt.
* **Semantik verbessert**
* **Erstellung des Elm Referats** 	
 	
 	
### 2.Sprint 06.11.2019 – 20.11.2019	
In diesem Sprint ging es uns darum die beiden Hauptkomponenten unseres Spiels zu entwickeln. Hierbei haben wir uns in zwei Gruppen mit jeweils zwei Personen aufgeteilt.
Ein Team kümmerte sich um die Ball Logik und das andere Team kümmerte sich um die Pongbar Logik. Jedes Teammitglied versuchte eigenständig eine Lösung zu entwickeln. Abschließend setzten sich die beiden Teammitglieder zusammen und bauten aus Ihren Lösungen eine gemeinsame Version. Diese Version wurde danach dem gesamten Team vorgestellt und gemeinsam mit diesem überarbeitet. Danach wurden Sie in unseren Masterbranch hinzugefügt.  
* **HTML Elemente mit position absolute	positionieren** <br>→ einheitlicher Style der HTML Elemente<br> → Bewegung einfacher möglich <br>→ unabhängig von float
* **Powerpoint Präsentation Elm erstellen**	
* **Farbanpassung**
* **Pongbar Logik:**<br>		
Erstellung eines keysDown Objektes <br>
Ein Eventslistener überprüft, ob in dem keysDown Objekt ein keyDown stattfindet und somit ein Keycode abgefragt wird und dieser den Boolean Wert true ausgibt. 	
Wird der Keycode im Keydown Objekt nicht mehr abgefragt da die Taste nicht mehr gedrückt wird, dann wird der Boolean Wert auf false gesetzt und der Keycode wird aus dem Objekt gelöscht.
In der checkedPressedKeys Funktion werden die verschiedenen Keycodes bzw. Keycodekombinationen abgefragt. 	
Wird eine der If/If else Anweisungen ausgeführt so wird die calculatePosition Funktion aufgerufen und der neue Position Wert der Pongbars berechnet. 		
Zudem wird in der Funktion calculatePosition die Begrenzung des oberen und des unteren Rands abgefragt.
* **Ball Logik:**<br>
Die Grundfunktion der BallLogic wurde entwickelt. <br>
Für verschiedene Berührungsfälle ändert sich jeweils der Richtungswinkel des Balls.
Falls der Ball die obere/untere Wand oder die zwei PongBars berührt, spiegelt sich der Richtungswinkel. Falls er die linke/rechte Wand berührt, wird ein Rundenneustart ausgelöst. Falls der Ball keinen der Fälle erfüllt, befindet sich der Ball im Spiel und bewegt sich in seinem Richtungswinkel weiter.
* **GameLoop:**<br>
GameLoop wird alle 0 Sekunden, also so oft wie möglich aufgerufen und simuliert dabei ähnlich wie bei einem Film, eine Abfolge an Bewegungen.
Um die Ballbewegung unabhängig von der Rechenleistung zu erhalten, ist die Variable frametime entstanden. Für die Ballbewegung wird eine bestimmte Anzahl an Pixel pro Durchlauf mit der Variable frametime multipliziert.
Dadurch bewegt sich das Objekt in einem Frame mal schneller und mal langsamer um schwankende fps auszugleichen. So ist die hinterlegte Strecke nach 1 Sekunde auf allen Rechnern gleich. [Siehe devindie HTML 5 Spiel programmieren](https://www.devindie.de/artikel/51/html-5-spiel-programmieren-%28live-demo%29/?site=77)
* **Testumgebung:**<br>
Das erste Test file wurde erstellt und die ersten Funktionen getestet.

### 3.Sprint 20.11.2019 – 04.12.2019
In diesem Sprint ging es darum das Spiel um weitere Funktionen zu erweitern und spielbar zu machen. Am Ende des Sprints hatten wir unsere erste spielbare Version fertiggestellt. <br>
* **Ball abprallen** <br>	
Probleme der Balllogik wurden in diesem Sprint nochmal überarbeitet.  <br> 
* **Timer** <br>
Die Timer Funktion die während des Games die Zeit hochzählt wurde erstellt.
* **Ball Reset und Random Angle Funktion**<br>
-BallReset: Wenn der Ball die linke oder rechte Wand berührt, wird er in die Mitte des Spielfelds gesetzt und erhält einen zufälligen Winkel aus der Funktion calcRandomAngle() <br>
-calcRandomAngle: Die Funktion berechnet eine zufällige ganze Zahl, die zwischen 30 und 330 liegt. Zahlen zwischen 160 und 200 werden ebenfalls ausgeschlossen, um zu verhindern, dass der Ball einfach nur senkrecht nach oben oder unten fliegt. <br>
* **Zählerfunktion** <br>
Erstellung einer Zählerfunktion, durch das Erstellen zweier Funktionen, welche jeweils die Punktzahl der beiden Spieler berechnet. Die Funktionen werden immer dann ausgeführt, wenn der Ball die linke oder rechte Seite des Spielfelds berührt.
Zählerfunktion links: wenn der Ball 	den linken Rand des Spielfelds berührt, dann wird in der Balllogik die Funktion countPointRight();aufgerufen. Dadurch wird der Punktestand links +1 erhöht. 		
Zählerfunktion rechts: wenn der Ball den rechten Rand des Spielfelds berührt, dann wird in der Balllogik die Funktion countPointLeft(); aufgerufen. Dadurch wird der Punktestand links +1 erhöht. 
* **JSDOM** <br>
Eine Simulation der HTML-Struktur wurde implementiert.	
 	
 	
### 4.Sprint 04.12.2019 – 18.12.2019
* **Refactoring Pongbar.js Code**
* **Geschwindigkeit anpassen:**<br>
Die Funktion “speedIncrease” wird 5-Mal pro Sekunde aufgerufen und erhöht die Ballgeschwindigkeit um 1. Wenn der Ball beim Rundenneustart zu schnell ist (>700), verringert die Funktion “ballSlowdown” die Geschwindigkeit.
* **Verzögerter Rundenstart:** <br>Wenn in der Balllogik der Fall der Wandberührung links oder rechts eintrifft, wird die Variable “ballMoving” auf false gesetzt und nach einer Sekunde wieder zurück auf “true”. Dadurch steht der Ball nach dem Aufruf von ballReset() für eine Sekunde in der Mitte still.
* **Geschwindigkeitsanzeige:** <br>
Einblendung am unteren Spielfeldrand implementiert, die die aktuelle Ballgeschwindigkeit anzeigt.
* **Starttext:** <br>
Vor Spielstart wird auf dem Spielfeld der Satz “Press Space To Start” angezeigt. Dieser verschwindet, wenn das Spiel beginnt.

* **Js Dateien aufteilen**
* **Refactoring timer.js** <br>
Die Timer Funktion besteht aus einer Hauptfunktion startCounter die aus dem main.js aufgerufen wird um erst bei Klick zu starten. 
Diese Funktion ruft die timeLoop Funktion auf wenn timerRunning false ist. 
Die Funktion timeLoop definiert die Varibale dif und loopt durch das Aufrufen der Funktion setTime den Timer jede Sekunde.
Die setTime Funktion setzt die Minuten und Sekunden zusammen. 
Zusätzlich wurde in diesem Sprint hinzugefügt, dass sowohl der Timer als auch der Ball erst bei Drücken der Leertaste oder bei Klick ins Spielfeld starten.	

* **Browserify** <br>
[Browserify](http://browserify.org) ist ein nodejs-Plugin bündelt unsere JavaScript-Dateien in einer bundle.js-Datei. So müssen wir unserer HTML-Datei nur ein Script einfügen.
* **Test DOM Manipulation** <br>
Nach vielen Experimenten mit jest und JSDOM, endlich erfolgreich Tests geschrieben.
* **getterDOM/setterDOM implementiert** <br>
Statt viele `document.getElementById()` haben wir alle DOM-Abfragen und -Manipulationen ausgegliedert. getterDOM holt alle HTML-Objekte. setterDOM verändert die HTML-Stile der einzelnen Objekte.
Diese Ausgliederung behebt viele Test-Probleme. Jest konnte alle HTML-Objekte nicht finden und lieferte ein undefiend. Wir können nun die Funktionen "mocken" und simulieren so angepasste Test-Objekte.	
<br> 	
Nach dem 4 Sprint war es unser Ziel eine spielbare Version zu erhalten, welche keine Bugs mehr enthält und sauberen Code beinhaltet. Deshalb hatten wir die folgenden Issues für diesen Sprint festgelegt. 	


### 5.Sprint 18.12.2019 – 15.01.2020
* **Implementierung CI- Server**
* **Töne/Sound:** <br>
Töne für das Abprallen des Balles, ein kleiner Jingle für den Spielstart, sowie ein kurzer Loop / Song als Hintergrundmusik wurden erstellt / komponiert.
<br>Die Töne wurden über HTML implementiert und werden in Javascript über die Funktion “playSound” mit einem jeweiligen Keyword abgespielt.
* **Hintergrund** <br>
CSS Keyframe Animation eines farbigen divs.
* **Stryker:**<br>
Zu Beginn: 440 Survivor <br>
Die Survivor sollten reduziert werden durch eine höhere Testabdeckung <br>
Später: 260 Survivor

### Abschlusssprint 15.01.2020 - 23.01.2020
* **Abschlussarbeiten**


### Abweichungen vom normalen Scrum Prozess:
**Sprint Review:** <br>
Ein paar Tage vor dem Sprint Review Meeting (meist Sonntag), fand ein internes Meeting zur Vorbereitung des Review Meetings statt. Hier haben wir unsere Ergebnisse des Sprints besprochen, zusammengefügt und bereits erste Ideen für den kommenden Sprint gesammelt. In dem Sprint Review Meeting mit unserem PO haben wir gemeinsam die Ergebnisse des vergangenen Sprints besprochen. Dabei wurden Verbesserungen vorgeschlagen, welche nach der Besprechung umgesetzt wurden. Jedoch gilt der Sprint in einem Scrum Prozess nach dem Sprint Review offiziell als beendet und es werden neue Issues bearbeitet. In unserem Scrum Prozess mussten die Änderungen aus dem vorherigen Sprint im neuen Sprint umgesetzt werden. Dies sollte normalerweise nicht so sein.

**Daily Scrum Meeting:** <br>
Desweiteren wird in einem normalen Scrum Prozess täglich ein Daily Scrum Meeting abgehalten. Dort gibt jedes Teammitglied ein kurzes Update über seinen aktuellen Arbeitsstand, seine momentane Aufgabe und welche Probleme bei Ihm auftreten. Diese Art von Meetings haben bei uns nicht stattgefunden. Wir haben in einem gemeinsamen Gespräch nach dem Sprint Review die Aufgaben für den neuen Sprint untereinander verteilt. Somit konnte jeder seine Aufgabe bis kurz vor dem nächsten Sprint Review eigenständig bearbeiten. Die Teammitglieder standen jedoch täglich in Kontakt und haben sich bei Fragen gegenseitig unterstützt.

**Scrummaster und Team:** <br>
Im klassischen Scrum Prozess setzt das Team die geforderte Aufgabe um und der Scrummaster sorgt dafür, dass die Scrum Methode angewendet wird. Außerdem übernimmt der Scrummaster eine moderierende Rolle und räumt Impediments aus dem Weg.
Bei uns gab es jedoch keine strikte Trennung zwischen dem Scrummaster und dem Team. Markus hat in unserer Gruppe sowohl die Rolle des Scrummasters als auch die Rolle eines Teammitgliedes übernommen.
Insgesamt haben wir einige Eigenschaften des klassischen Scrum Prozesses auf unser Projekt angewendet und darauf angepasst. Wir haben uns zuerst mit den wesentlichen und wichtigen Issues auseinander gesetzt, sodass wir zum Ende jedes Sprints immer ein vorzeigbares Produkt abliefern konnten. Somit ist unser Spiel zum Ende des Projekts ein spielbares, testgetriebenes Pongbar Game ohne störende Bugs geworden. Features wie PowerUps, neue Levels oder ein aufwendiges Design waren in dem Zeitraum leider nicht mehr möglich.




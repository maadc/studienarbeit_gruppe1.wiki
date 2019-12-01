## **Neuen Featur-Branch erstellen**

`$ git checkout -b 'branchname'`

Wenn ihr diesen Befehl ausführt wird von dem aktuell besuchten Branch ein Klon erstellt. Ihr wechselt dann automatisch auf euren neuen Feature-Branch.

Benennung nach Issue und Titel. Beispiel: `#X Feature X`

Wichtig: Vorher müssen entweder alle Änderungen widerrufen oder commitet werden.

## **Branch veröffentlichen**

`$ git push --set-upstream origin 'branchname'`

Oder unten links bei VS-Code, auf das Symbol mit den zwei Pfeilen, die einen Kreis bilden.

## **Feature erstellen und commiten**

`$ git add *'` - fügt alle neu erstellten Datein hinzu
`$ git commit -m 'Nachricht in der steht, was ihr gemacht habt'` - stellt Änderungen bereit
`$ git push` - veröffentlicht Änderungen

Oder ihr macht das in der IDE mit dem Git-Tool.


Oder unten links bei VS-Code, auf das Symbol mit den zwei Pfeilen, die einen Kreis bilden.

## **Pull request erstellen**

Nachdem das Feature erstellt ist brauchen wir einen Pull request, damit auch das Team über die Änderungen bescheid weis. Dieser wird in GitHub erstellt. 

Im Menü bei: `Code | Issues | Pull requests`

Dort müsst ihr auf `New pull request` und euren Branch auswählen. Jetzt werden euch alle Änderungen und commits angezeigt. Gleichzeitig könnt ihr **über** den grünen Knopf `Create pull request` auswählen, wohin das Feature implementiert werden soll. In unserem Fall, meistens in den master-Branch.

Danach klickt ihr auf `Create pull request`. Hier könnt ihr euer Feature und die Änderungen beschreiben. Möglichst ausführlich und leicht verständlich. Damit jedes Teammitglied auch versteht, was geändert wurde.

## **Mergen**

Der Pull-Request wurde erstellt, nun liegt es am Team, diesen zu überprüfen. Mindestens ein Team-Mitglied sollte verstanden haben, was gemacht wurde. Das dient der Sicherheit, falls der Ersteller dieses Features nicht mehr weiter entwickelt.

Jeder kann nun den Pull-Request kommentieren oder ggf. auch bearbeiten, falls einige Stellen im Code noch verbessert werden müssen. Wenn alles passt, kann der Branch **verschmolzen **werden.

Dazu müssen ggf. Konflikte betrachtet und bearbeitet werden. Damit sich kein Code überschreibt muss hier besonders aufgepasst werden. 

## **Refactoring**

Nach einem Merge ist der neu hinzugefügte Code meist unpassend in der Code-Base eingefügt worden. Schau drauf, dass der Code eine gute Struktur beibehält und verbessere ggf. einige Stellen.
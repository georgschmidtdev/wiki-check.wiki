# Aufgabenverteilung

**contentScript.js** - Georg

**Testing** - Georg

**Styling (CSS, Icon, Illustration)** - Lisa, Kristin

**einfache Bugfixes** - Lisa, Kristin

**Webpack** - Konstantin

**Kontextmenü** - Lisa, Kristin

**personalisierte Liste** - Lisa, Kristin, Georg

**Icon-Menü** - Lisa, Kristin, Georg

**Background-Script** - Lisa, Kristin, Georg

**Wiki/Dokumentation** - Lisa, Kristin, Konstantin

---

**Georg**
* contentScript.js
* Testen

**Lisa, Kristin**
* Styling (CSS, Icon, Illustration)
* einfache bug-fixes
* Kontextmenü

**Konstantin**
* Webpack

**Georg, Lisa, Kristin**
* personalisierte Liste
* Icon-Menü
* Background-Script

Da wir meistens mit Pair-Programming gearbeitet haben, müssen die Commits von Lisa und Kristin immer zusammen gesehen werden. Für die eben aufgelisteten Funktionen von Georg, Lisa und Kristin müssen die Commits auch gemeinsam berücktsichtigt werden.

# Herangehensweise
Zu Beginn des Projekts war die größte Hürde, dass wir wenig bis garkeine Kenntnisse von Javascript hatten. Obwohl in der Vorlesung verschiedene Frameworks behandelt wurden, entschieden wir uns gegen diese. Unsere Extension baut stattdessen auf reines VanillaJS, denn wir wollten uns auf das Erlenen von JavaScript beschränken.

# wiki-check Schritt für Schritt
## Scrum-Verfahren
Das Scrum-Verfahren wurde vorausgesetzt. Deswegen erarbeiteten wir zu Projektbeginn User-Stories, um die Ziele zu setzen. Anschließend teilten wir die User-Stories auf zweiwöchige Abschnitte auf, in denen sie bearbeitet und unserem Dozenten präsentiert werden sollten. In der Praxis zeigte sich, dass sich das Scrum-Verfahren für uns aufgrund geringer anfänglicher Kenntnisse und weiterer Studienmodule als unpraktisch erwieß. Deswegen ließen wir Daily-Scrums wegfallen und reduzierten den Umfang unserer Extension.
## User-Stories (nach Reihenfolge der Sprints)
### Sprint 1

Wir konnten uns zwei Szenarien vorstellen, wie unsere Extension genutzt wird:
* der User markiert ein Wort und kann dieses über das Kontextmenü nachschlagen.
* der User tippt das gesuchte Wort in ein Suchfeld ein.

Ursprünglich wollten wir uns auf eine der beiden Möglichkeiten beschränken, stellten aber fest, dass es für die User Experience von Vorteil sei, beide Varianten anzubieten. Gleichzeitig bereiteten wir die Präsentation über Angular vor.

### Sprint 2
* Wikipedia-Artikel zu gesuchtem Wort ausgeben. Diese User-Story haben wir während dieses Sprints leider nicht geschafft. 
* Das ZIP-Deployment sollte dem Product-Owner dazu dienen, die verschiedenen Releases als Zip-Datei herunterzuladen und im Entwicklermodus testen zu können. Im Nachhinein brauchen wir dieses Feature allerdings nicht, da unser Code auf Github einsehbar ist.

### Sprint 3
* Wikipedia-Artikel zu gesuchtem Wort ausgeben (User-Story aus Sprint 2). Hierfür fanden wir ein geeignetes Tutorial: https://www.freshman.tech/wikipedia-javascript/

Aus dem vorherigen Sprint hatten wir gelernt, dass wir uns mit den User-Stories überfordert gefühlt hatten. Deswegen einigten wir uns, dass wir ab sofort den Umfang für die kommenden Sprints reduzieren wollten. 

### Sprint 4
* markierter Text als Suchanfrage

Während dieser zwei Wochen fanden wir aufgrund anderer Hochschulprojekte keine Zeit für Web-Engineering. 

### Sprint 5
* markierter Text als Suchanfrage (User-Story aus Sprint 4)
* Testen

Da wir "markierter Text als Suchanfrage" schnell bearbeiten konnten und das komplizierte Testen von Chrome Extensions in diesem Sprint zu keinem Ergebnis führte, entschlossen wir spontan weitere Features umzusetzen. Diese waren ursprünglich nur  optional geplant, wir fassten sie zusammen, indem wir die personalisierte Liste im Icon-Menü ausgeben:

* Icon-Menü
* personalisierte Liste

In diesem Sprint nutzen wir Pair-Programming intensiv, um uns bei Fragen, die auftauchen, schnell gegenseitig zu helfen.

### Nach Sprint 5
Der Product Owner gab uns anhand der Einsteigerextension Beispiele für Tests mit Benutzung der Chrome-API, die Google selbst zur Verfügung stellt. Daraufhin wurden folgende noch offene Issues bearbeitet:
* Tests schreiben
* Testabdeckung überprüfen
* contentScript.JS in mehrere kleinere Files aufteilen, damit das Testen leichter fällt
* mitHilfe von Webpack die einzelnen JavaScript-Files wieder zusammenführen, damit die Extension in Chrome lauffähig ist. Diese Funktionalität haben wir wieder verworfen, da wir die contentScript.JS wieder zusammengeführt haben.
* Icon-Menü ohne Reload-Button
* CSS für das Artikel-Ergebnis-Fenster und CSS für die personalisierte Liste anpassen
* Icon erstellen
* Icon in Kontextmenü einbinden
* Illustration erstellen und in das Popup-Menü einbauen

# Probleme bei der Entwicklung
## Kontextmenü

Das Kontextmenü fiel uns zunächst schwer. Wir standen vor folgenden Problemen:
* "Search on Wikipedia" im Kontextmenü war nicht sichbar. 
* Als "Search on Wikipedia" im Kontextmenü sichtbar war, wurden keine Ergebnisse beim Klick darauf geliefert.
* Nach vielen Versuchen waren Einträge nur sichtbar mithilfe eines komplizierten Codes, den wir nicht richtig verstanden und mit dem wir nicht weiterarbeiten konnten. Google Chrome stellt zwar eine Dokumentation für das Erstellen von Extensions zur Verfügung. Sie ist aber auf einem Niveau für erfahrene Entwickler formuliert. Uns fiel es schwer bis kaum machbar, diese Inhalte abstrakt auf unser Projekt anzuwenden.
* wie konnten wir den Code refactoren, damit er für uns verständlicher und nutzbar wäre? 

## Wikipedia-Artikel zu gesuchtem Wort ausgeben:
Lisa und Kristin passten den ineinander verschachtelten Code aus Sprint 1 so an, dass es für das weitere Coden brauchbarer war. Das kostete so viel Zeit, dass die eigentliche User-Story, nämlich der Durchstich, ohne Georgs Zutun nicht möglich gewesen wäre. 

## Icon-Menü:
Die gespeicherten Artikel wurden nur angezeigt, wenn man auf einen "neu laden"-Button klickte. Das führte zu einer unbefriedigenden User Experience. 

## Testen:
Das Testen fiel uns besonders schwer. Da unsere Extension stark von der Chrome API abhängt, wurde bei jeglichen Tests stehts "Chrome is not defined" ausgegeben. Keiner der Tests funktionierte, weil Jest die chromespezifischen Befehle nicht kennt. Wir stießen zwar auf sinon und mocks als Testhilfe, konnten mit diesen Helfern aber ohne die Erklärungen des Dozenten nichts anfangen.

# Fazit
Das Projekt gestaltete sich schwierig, was vor allem daran lag, dass keiner von uns davor schon einmal mit JavaScript gearbeitet hatte. Wir fühlten uns ins kalte Wasser geworfen. Mit Testen fühlten wir uns oft überfordert. Während des Projekts fanden wir den für uns besten und erfolgreichsten Weg in gemeinsamen Programmiersessions.

Es hätte ein klar festgestecktes Ziel für die Studienarbeit gesetzt werden müssen. Aus unserer Sicht war es wenig sinnvoll in jeder Stunde neue Tools vorgestellt zu bekommen, die wir zusätzlich in der Studienarbeit benutzen sollten. Anstelle eines klaren Umfangs addierten sich bis zum Schluss immer wieder neue Anfoderungen an die Studienarbeit auf. 





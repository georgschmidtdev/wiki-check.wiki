# background.js
Das Background-Script läuft konstant im Hintergrund. Es dient der Einfügung des Popup-Menüs. Mit dem BackgroundScript werden  Eintrag und Klick im Kontextmenü ermöglicht. 

# contentScript.js
Wenn das contentScript eine Nachricht aus dem Backgound-Script erhält wird die `function receiveMessage` ausgeführt. Dort wird entschieden, ob diese Nachricht gesendet wurde, um den Wrapper einzufügen oder, ob das Kontextmenü geklickt wurde.

Wenn das Kontextmenü geklickt wurde wird die `function fetchResults` mit dem aktuell markierten Text ausgeführt. Diese Funktion erzeugt zu dem Suchbegriff einen Link. Sie sendet einen http-Request an den Link, der eine JSON-Datei zurückliefert. 
Wenn die JSON-Datei keine Suchergebnisse beinhaltet, wird der Fehler 'no results found' mit Hilfe der `function displayError` ausgegeben. Wenn Sie Ergbenisse enthält wird die `function displayResults` aufgerufen. Der markierte Text wird ständig aktualisiert.
Im anderen Fall fügt die `function insertWrapper` die Suchleiste `<form name="searchForm">` und das `<div id="resultWrapper">`, in dem die Ergebnisse ausgegeben werden, ein. Erst danach wird die `function main` ausgeführt. Sie fügt zur Suchleiste das Event 'submit' und zum X das Event 'click' hinzu. 
Bei `let submitEvent = 'submit'`wird die `function handleSubmit(event)`ausgeführt. Der Text aus dem Suchfeld wird dann ebenfalls der `function fetchResults` übergeben. 
Beim Klick auf das X wird die `function clearResults()`aufgerufen.
In der `function displayResults` wird für jedes Ergebnis die `function insertResult` aufgerufen. Diese fügt das Suchergebnis als HTML-Block ein.

Außerdem ruft die `function displayResults` die `function saveArticle`auf. Die Variable saveButton wird ein Array mit allen Buttons übergeben. Dieses Array ist das Ergebnis der `function assignSaveButtons`. 
Für jedes Element in dieser Liste werden der Titel und Link zum Wikipedia-Artikel gespeichert. 
Der aktuelle Inhalt des Chrome-Storage wird heruntergeladen. Das Ergebnis wird der `function updateWatchList` übergeben.

In der `function updateWatchList` werden mit dem Titel und dem Link ein neues Objekt `newEntry` erstellt. Dieses Objekt wird an das Ende der zuvor heruntergeladenen Liste angefügt.

Der `function setWatchlist` wird das aktualisierte Array übergeben und stellt sicher, dass die alte Liste im Storage gelöscht wird und lädt danach die neue aktualisierte Liste hoch. (`function manageStorage`)

# popup.js
Das Popup-Script liest den zuvor gefüllten Speicher aus und setzt die gespeicherten Ergebnisse in die `<ul>` aus dem popup.html ein.
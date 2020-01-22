# Manifest

Die Datei manifest.json ist ein Grundbestandteil jeder Chrome-Exrtension. Hier werden verschiedene Parameter erfasst, die für das Funktionieren und das Veröffentlichen der Extension wichtig sind. Dazu gehört die aktuelle Versionsnummer der Extension, sowie der offizielle Name.
Außerdem sind in der manifest.json die Berechtigungen (permissions) aufgelistet, die die Extension zum Funktionieren benötigt.

# background.js
Das Background-Script läuft konstant im Hintergrund. Es enthält Listener, die verschiedene Events abfragen, außerdem stellt es Basisfunktionalitäten wie den Eintrag ins Kontextmenü zur Verfügung.

Die Funkton `let savedArticlesList = [];` erzeugt das Array, in dem die gespeicherten Artikel abgelegt werden.

Die Funktion `chrome.runtime.onInstalled.addListener(function() {
createContextMenu("Search on Wikipedia");
});` Führt die Funktion `createContextMenu`aus und erzeugt einen Eintrag im Kontextmenü mit der Beschriftung "Search on Wikipedia", wenn die Erweiterung installiert wurde oder Chrome aktualisiert wurde.

Der Listener `chrome.webNavigation.onCompleted.addListener(function(){` führt die Funktion `sendMessage(tabId, "insertWrapper");` aus, sobald die Webseite geladen wurde. Diese übergibt die Tab-ID sowie die String-Message "insertWrapper" an das Content-Script.

Der Listener `chrome.contextMenus.onClicked.addListener(function(){` führt die Funktion ` sendMessage(tabId, "contextSearch");` aus, wenn der Eintrag im Kontextmenü angeklickt wurde. Diese übergibt die Tab-ID sowie die String-Message "contextSearch" an das Content-Script.

# contentScript.js
Das Content-Script beinhaltet die Funktionalitäten der Extension. Im contentScirpt werden die HTML-Elemente erzeugt.

Wenn das Content-Script eine Nachricht aus dem Backgound-Script erhält wird die `function receiveMessage()` ausgeführt. Dort wird entschieden,
 1. ob das Kontextmenü geklickt wurde, oder,
 2. ob diese Nachricht gesendet wurde, um den Wrapper einzufügen.

**zu 1.**

Wenn das Kontextmenü geklickt wurde wird die `function fetchResults()` mit dem aktuell markierten Text ausgeführt. Die Variable `selection` wird laufend aktualisiert, wenn der Nutzer Text markiert. `function fetchResults()` erzeugt zu dem Suchbegriff einen Link und sendet an ihn einen http-Request, der eine JSON-Datei zurückliefert. 

Wenn die JSON-Datei keine Suchergebnisse beinhaltet, wird der Fehler 'No results found' mit Hilfe der `function displayError()` ausgegeben. Wenn sie Ergebnisse enthält wird die `function displayResults()` aufgerufen. 

**zu 2.**

Die `function insertWrapper()` fügt die Suchleiste `<form name="searchForm">` und das `<div id="resultWrapper">`, in dem die Ergebnisse ausgegeben werden, ein. Erst danach wird die `function main()` ausgeführt. Sie ergänzt 

  2.1. die Suchleiste mit dem Event 'submit' und 

  2.2. den Löschen-Button X mit dem Event 'click'. 

**zu 2.1**

`let submitEvent = 'submit'` führt `function handleSubmit(event)` aus. Der Text aus dem Suchfeld wird dann ebenfalls der `function fetchResults()` übergeben.

**zu 2.2** 

Ein Klick auf das X ruft `function clearResults()` auf.

Die `function displayResults()` beinhaltet zwei Funktionen:

 1. für jedes Ergebnis wird `function insertResult()` aufgerufen. Diese fügt das Suchergebnis als HTML-Block ein.

 2.  sie löst `function saveArticle()` auf. Der Variable saveButton wird ein Array mit allen Buttons übergeben. Dieses Array ist das Ergebnis der `function assignSaveButtons()`. Für jedes Element in dieser Liste werden Titel und Link zum Wikipedia-Artikel gespeichert. Der aktuelle Inhalt des Chrome-Storage wird heruntergeladen. Das Ergebnis wird der `function updateWatchList()` übergeben.

Die `function updateWatchList` erstellt ein neues Objekt `newEntry` mit dem Titel und dem Link. Dieses Objekt wird an das Ende der zuvor heruntergeladenen Liste angefügt. Sie wird der `function setWatchlist` überreicht. `function setWatchlist`  stellt sicher, dass die alte Liste im Chrome-Storage gelöscht wird und lädt danach die neue aktualisierte Liste hoch. Dies passiert in `function manageStorage`.

# popup.js
Wird der Chrome-Storage geändert führt das Popup-Script die `function displayWatchList()` aus. 
Sie übergibt das HTML-Element `watchListWrapper` der gleichnamigen Variablen und liest den Storage aus.
Zuerst wird die bestehende Liste geleert. Dann wird für jedes gespeicherte Ergebnis in der `<ul>` aus dem popup.html ein neuer Listeneintrag erstellt.
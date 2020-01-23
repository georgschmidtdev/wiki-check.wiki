# Manifest

Die Datei manifest.json ist ein Grundbestandteil jeder Chrome-Extension. Hier werden verschiedene Parameter erfasst, die für das Funktionieren und das Veröffentlichen der Extension wichtig sind. Dazu gehört die aktuelle Versionsnummer der Extension sowie der offizielle Name.

Außerdem sind in der manifest.json die Berechtigungen (permissions) aufgelistet, die die Extension zum Funktionieren benötigt, beispielsweise die permission `contextMenus` , die Zugriff auf die chrome.contextMenus API ermöglicht, um einen Eintrag im Kontextmenü hinzuzufügen.

Außerdem sind hier alle Content-Scripts aufgelistet und verlinkt (diese enthalten verschiedene Funktionen sowie CSS Stylesheets). Auch das Background-Script, das jede Chrome-Extension benötigt, ist hier verlinkt.

In der manifest.json sind außerdem die Icons für das Plugin-Symbol in der Browserleiste sowie für den Eintrag im Kontextmenü in verschiedenen Auflösungen verlinkt.

# background.js
Das Background-Script läuft konstant im Hintergrund. Es enthält Listener, die verschiedene Events abfragen, außerdem stellt es Basisfunktionalitäten wie den Eintrag ins Kontextmenü zur Verfügung.

Mit `let savedArticlesList = [];` wird das Array erzeugt, in dem die gespeicherten Artikel abgelegt werden.

Die Funktion `chrome.runtime.onInstalled.addListener(function() {createContextMenu("Search %s on Wikipedia");
});` Führt die Funktion **`createContextMenu`** aus und erzeugt einen Eintrag im Kontextmenü mit der Beschriftung "Search [markierter Begriff] on Wikipedia", wenn die Erweiterung installiert oder Chrome aktualisiert wurde.

**`createContextMenu`** erzeugt einen Eintrag im Kontextmenü des Browsers.
Hier ist neben der ID des Eintrags auch definiert, welcher Text als Eintrag angezeigt wird ("title"; wird übergeben aus dem Funktionsaufruf des .onInstalled Listeners). Außerdem wird mit "contexts" definiert, dass der Eintrag nur dann im Kontextmenü angezeigt wird, wenn markierter Text angeklickt wird.

Der Listener `chrome.webNavigation.onCompleted.addListener` führt die Funktion **`messageHandler("insertWrapper", sendMsg)`** aus, sobald die Webseite geladen wurde.

Der Listener **`chrome.contextMenus.onClicked.addListener`** führt erneut die Funktion **`message Handler`** aus und übergibt dieses Mal als Argumente den String "context Search" sowie den Funktionsaufruf von `sendMsg`.

In der Funktion `messageHandler` ist beschrieben, dass (wenn die Tab-ID nicht ungültig ist), die Funktion `sendMsg` ausgeführt wird.

Die Funktion **`sendMsg`** übergibt die Tab-ID sowie die an sie übergebenen Argumente an das Content-Script. 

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

 2.  sie löst `function saveArticle()` aus. 

In der `function saveArticle()` wird für jedes Button HTML-Element in saveButtons mit der `function assignSaveListeners()` ein eventListener hinzugefügt. Die `function assignSaveListeners` erstellt für jeden Button der geklickt wurde einen Eintrag für die watchList (im popup.js) und ruft `function clearStorage()` auf.
Die `function clearStorage()` erstellt eine Variable oldWatchList, übergibt dieser die aktuelle watchList und löscht den Chrome Storage. Sie ruft dann als Callback die `function updateStorage()` auf. In dieser wird das Objekt newEntry an das Ende der watchList angefügt und der Chrome Storage aktualisiert.

# popup.js
Wird der Chrome-Storage geändert führt das popupScript die `function getWatchList()` aus, liest den Storage aus und übergibt das Ergebnis watchList als result an die `function displayArticles()`. Die `function displayArticles()` leert zuerst das Popup-Menü und führt für jedes Element in watchList die `function insertArticle()` aus. Diese `function insertArticle()` erstellt in der `<ul>` aus dem popup.html die Listeneinträge.
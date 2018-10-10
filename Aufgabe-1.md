[Aufgabenstellung als PDF](https://inet.haw-hamburg.de/teaching/ws-2018-19/verteilte-systeme/lab1.pdf)

## Programmaufbau
Das Serverprogramm wird aus `CMessageService` Klasse bestehen, welche das in der
Aufgabe gegebene `IMessageService` Interface implementiert. Zum verwalten von
Clientverbindungen gibt es eine `Client` Hilfsklasse, welche eigentlich nur die
Funktion eines Structs bietet. Ein Objekt der `Client` Klasse hat eine Queue
ueber den Datentyp String, welche den FIFO Messagebuffer darstellt, und einen
Timestamp des letzten Zugriffs.

Die Clients werden von dem Server ueber eine Map verwaltet, welche ClientIDs auf
`Client` Objekte zuordnet.
Weiterhin hat der Server eine Zaehvariable fuer MessageIDs.

Das Clientprogramm wird ueber die Klasse `CMessageClient` realisiert, welche sich
von einer GUI Klasse ableitet. Eigenlich sollte man hier das Model-View-Control
Pattern anwenden, jedoch wurde es hier wissentlich weggelassen, da unnoetig
komplziert.

![](https://raw.githubusercontent.com/wiki/plushvoxel/Verteilte-Systeme-Lab/png/Aufgabe%201.png)

## Fehlersemantik

### "Der Server implementiert eine 'At-most-once' Fehlersemantik in der Nachrichtenauslieferung"
Dies wird realisiert, indem der Server fuer jeden Client einen eigene Messagequeue
hat. Wenn ein Client die naechste fuer es bestimmte Message von Server erfrage,
so wird diese vom Buffer gepopt und kann somit maximal ein mal gesendet werden.

### "Hierbei implementiert der Client eine 'At-least-once' Fehlersemantik in der Nachrichtenzustellung."
Wenn beim senden der Nachricht vom Client an den Server ein Fehler auftritt, so
wird dies so oft wieder versucht, bis es erfolgreich war oder eine
Abbruch/Fehlerbedingung erreicht und die Verbindung zum Server als unterbrochen
erkannt wird.

### "Hierbei implementiert der Client eine 'Maybe' Fehlersemantik im Nachrichtenabruf"
Der Client pollt den Server in regelmaessigen Zeitabstaenden bzgl. neuer Nachrichten.
Liegt eine vor, so wird sie als String zurueckgegeben. Liegt keine vor, kommt
`null` zurueck.

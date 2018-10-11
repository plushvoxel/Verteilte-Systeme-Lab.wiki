[Aufgabenstellung als PDF](https://inet.haw-hamburg.de/teaching/ws-2018-19/verteilte-systeme/lab1.pdf)

## Programmaufbau
Das Serverprogramm wird aus der `CMessageService` Klasse bestehen, welche das in
der Aufgabe gegebene `IMessageService` Interface implementiert. Zum verwalten von
Clientverbindungen gibt es eine `Client` Hilfsklasse, welche eigentlich nur die
Funktion eines Structs bietet. Ein Objekt der `Client` Klasse hat eine Queue
ueber den Datentyp String, welche den FIFO Messagebuffer darstellt fuer diesen
Clientdarstellt, und einen Timestamp, um die letzte Zugriffszeit des Clients zu
marken.
Die Clients werden von dem Server ueber eine Map verwaltet, welche ClientIDs auf
`Client` Objekte zuordnet.

Der Timestamp der `Client` Klasse dient zum Erkennen, ob man einen Client vergessen
kann. Hierzu wird der Timestamp des zu einem Client gehoerendem Objekts immer auf
die aktuelle Systemzeit gesetzt, wenn die Methode `nextMessage` aufgerufen wird.
In regelmaessigen Intervallen wird vom Server bei allen Client Objekten
ueberprueft, ob das Timeoutintervall ueberschritten wurde und der Client wird ggf.
vergessen (indem man das zugehoerige `Client` Objekt aus der Map loescht).

Weiterhin hat der Server eine Zaehvariable fuer MessageIDs.

Das Clientprogramm wird ueber die Klasse `CMessageClient` realisiert, welche sich
von einer GUI Klasse ableitet. Eigenlich sollte man hier das Model-View-Control
Pattern anwenden, jedoch wurde es hier wissentlich weggelassen, da unnoetig
komplziert.

Beim Client kann man in der GUI die Adresse des Serverhosts eingeben und sich dann
verbinden. Sobald der Client verbunden ist, wird mit einem Timer regelmaessig die
`nextMessage` Methode beim Server aufgerufen und das Ergebnis auf der GUI ausgegeben.
Weiterhin bietet die GUI ein Eingabefeld und einen "Senden" Button, bei dessen
Drueckung der Inhalt des Eingabefelds ueber die `newMessage` Methode an den Server
gegebene wird.

Beim Sendne einer Nachricht vom Client an den Server passiert kein Local Echo.
Das Echo passiert ueber den Server. So kann man schnell erkennen, ob die Verbindung
funktioniert.

![](https://raw.githubusercontent.com/wiki/plushvoxel/Verteilte-Systeme-Lab/png/Aufgabe%201.png)

## Fehlersemantik
#### Aus den Folien
![At Least Once Semantik](https://raw.githubusercontent.com/wiki/plushvoxel/Verteilte-Systeme-Lab/png/at%20least%20once%20Semantik.png)
![At Most Once Semantik](https://raw.githubusercontent.com/wiki/plushvoxel/Verteilte-Systeme-Lab/png/at%20most%20once%20Semantik.png)

| Fehlersemantik | Wiederholung einer Anfrage | Filterung von Duplikaten | Notes|
|---|---|---|---|
| Maybe         | Nein  | Nein  | - |
| At-least-once | Ja    | Nein  | Wiederholte Ausführung |
| At-most-once  | Ja    | Ja    | Wiederholte Antwort |
| Exactly-once  | Nein  | Nein  | - |

| Fehlersemantik | Fehlerfreier Ablauf | Nachrichtenverluste |Ausfall des Servers |
|---|---|---|---|
| Maybe | Ausführung: 1<br>Ergebnis: 1 | Ausführung: 0/1<br>Ergebnis: 0 | Ausführung: 0/1<br>Ergebnis: 0|
| At-least-once | Ausführung: 1<br>Ergebnis: 1 | Ausführung: >= 1<br>Ergebnis: >= 1 | Ausführung: >=0<br>Ergebnis: >=0 |
| At-most-once | Ausführung: 1<br>Ergebnis: 1 | Ausführung: 1<br>Ergebnis: 1 |  Ausführung: 0/1<br>Ergebnis: 0 |
| Exactly-once | Ausführung: 1<br>Ergebnis: 1 | Ausführung: 1<br>Ergebnis: 1 | Ausführung: 1<br>Ergebnis: 1 |


### "Der Server implementiert eine 'At-most-once' Fehlersemantik in der Nachrichtenauslieferung"
Dies wird realisiert, indem der Server fuer jeden Client einen eigene Messagequeue
hat. Wenn ein Client die naechste fuer es bestimmte Message von Server erfrage,
so wird diese vom Buffer gepopt und kann somit maximal ein mal gesendet werden.

Bei einem Nachrichtenverlust vom Client zum Server wirft der Methodenaufruf beim
Client eine Exception, auf welche dieser mit einer Wiederholung des Methodenaufrufs
reagiert. Bei einer gewissen Anzahl an Wiederholungsversuchen (z.B. 10) wird der
Server als ausgefallen erkannt.

Weiterhin muss die Logik auf der Serverseite vorsehen, dass die Message erst nach
einem erfolgreichen Durchlauf von der Queue genommen wird. Dies sorgt dafuer, dass
bei einem Nachrichtenverlust vom Server zum Client keine Message verloren geht
(sich die Ergebnisse der beiden Bearbeitung des Request nicht unterscheiden.)

### "Hierbei implementiert der Client eine 'At-least-once' Fehlersemantik in der Nachrichtenzustellung."
Wenn beim Senden der Message vom Client an den Server eine Exception auftritt,
weil die Nachricht verloren geht, so veranlasst dies Sendewiederholungen, bis
entweder ein Versuch erfolgreicht war oder der Server nach einer gewissen Anzahl
an Wiederholungsversuchen (z.B. 10) als ausgefallen erkannt wird.

### "Hierbei implementiert der Client eine 'Maybe' Fehlersemantik im Nachrichtenabruf"
Der Client pollt den Server in regelmaessigen Zeitabstaenden bzgl. neuer Nachrichten.
Liegt eine vor, so wird sie als String zurueckgegeben. Liegt keine vor, kommt
`null` zurueck.

Wenn beim Pollen die Nachricht vom Client an den Server verloren geht, so wird
dies auf der Clientseite durch eine Exception erkannt. Diese kann ignoriert werden,
da man es in einem bestimmten Zeitabstand wieder probiert.

Der Fall eines Nachrichtenverlusts vom Server zum client wurde bereits bei der
"Nachrichtenauslieferung" erlaeutert.

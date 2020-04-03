## Problem
Wie haben wir einen verteilten state über mehrere browser?

## Vorschlag
* Wir verwenden Vuex mit Mutations. 
* Jede lokale Mutation im jeweiligen Board wird an einen Websocket gesendet. 
* Die Mutation wird dann an alle Browser verteilt. 
* Diese Mutation wird dann wieder auf den lokalen Vuex angewendet.
* Der Server macht alle Mutationen mit und hat somit immer den letzten Stand

## Warum
Wir sollten eine möglichst "dumme" und schnelle Implementierung haben.

## Implementierung
* Mutationen müssen beim senden an den server einen Zeitstempel/Versionsnummer erhalten. 


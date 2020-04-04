## Problem
Wie haben wir einen verteilten state über mehrere browser?

## Vorschlag
* Wir verwenden Vuex mit Mutations. 
* Jede lokale Mutation im jeweiligen Board wird an einen Websocket gesendet. 
* Die Mutation wird dann an alle Browser verteilt. 
* Diese Mutation wird dann wieder auf den lokalen Vuex angewendet.
* Der Server macht alle Mutationen mit und hat somit immer den letzten Stand

## Warum
Wir sollten eine möglichst "dumme" und schnelle Implementierung haben. So können wir die ganze Entwicklung "lokal" machen und sobald wir soweit sind, noch den Sync-Teil integrieren. Stores/Muttations kennen wir alle.

## Implementierung
* Mutationen müssen beim senden an den server einen Zeitstempel/Versionsnummer erhalten. 
* Mutationen sollten möglichst granular geschehen um Konflikte zu vermeiden. Also nur die Keys, die wirklich geändert wurden, werden gesendet. 

## Status
Ich habe von einem privaten projekt einwenig code, den man wiederverwenden kann. Damals hate ich auf Heroku gehostet. 

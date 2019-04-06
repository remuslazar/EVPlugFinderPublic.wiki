Kontext und Motivation
--

Es geht hier um die UX wo der Benutzer den sog. "Ursprung" (Origin) der Suche setzen kann. Hier kann der Benutzer ein POI setzen, was entweder:

1. über die Suche gefunden wird
2. die aktuelle Position ist
3. aus der eigenen Historie
4. aus dem Adressbuch

ausgewählt wird.


Aktuelle UX
--

Aktuell unterstützt die App lediglich eine Umkreissuche und das aktuelle UX hat auch einige Defizite, wie in den folgenden Screenshots sichtbar:

<img src="/remuslazar/EVPlugFinderPublic/blob/master/img/set-origin-1.png?raw=true" width="49%">
<img src="/remuslazar/EVPlugFinderPublic/blob/master/img/set-origin-2.png?raw=true" width="49%">


Along the Route Feature
--

Als neues Features wird die App, zusätzlich zu der Umkreissuche auch eine sog. "entlang der Route" Suche, wo Ladestationen entlang einer Route angezeigt werden, implementieren. Hierfür muss der Benutzer das Ziel der Route angeben und die UX sollte das dem User auch kommunizieren, damit er weiß, welche Semantik das POI hat.

<img src="/remuslazar/EVPlugFinderPublic/blob/master/img/set-origin-ng-1.png?raw=true" width="49%">
<img src="/remuslazar/EVPlugFinderPublic/blob/master/img/set-origin-ng-4.png?raw=true" width="49%">

### Features

* Neues Segmented Control, der Benutzer kann sich für eine der beiden Möglichkeiten entscheiden
* Description Text: die gewählte Funktion wird beschrieben.
* Wenn der User "entlang der Route" ausgewählt hat, wird dynamisch einen 2. Segmented Control eingeblendet, wo der Benutzer wahlweise Start und Ziel eingeben kann. Start ist vorgelegt mit dem letzten POI, was der Benutzer für die Umkreissuche ausgewählt hat. Er kann er aber noch ändern.
* Sobald der Benutzer hier das Ziel ausgewählt hat, wird die Route berechnet und die Ladestationen entlang der Route werden auf der Karte visualisiert.

<img src="/remuslazar/EVPlugFinderPublic/blob/master/img/set-origin-ng-5.png?raw=true" width="49%">
<img src="/remuslazar/EVPlugFinderPublic/blob/master/img/set-origin-ng-6.png?raw=true" width="49%">

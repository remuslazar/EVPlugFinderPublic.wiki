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

<img src="/remuslazar/EVPlugFinderPublic/blob/master/img/set-origin-1.png?raw=true" width="45%">
<img src="/remuslazar/EVPlugFinderPublic/blob/master/img/set-origin-2.png?raw=true" width="45%">


Along the Route Feature
--

Als neues Features wird die App, zusätzlich zu der Umkreissuche auch eine sog. "entlang der Route" Suche, wo Ladestationen entlang einer Route angezeigt werden, implementieren. Hierfür muss der Benutzer das Ziel der Route angeben und die UX sollte das dem User auch kommunizieren, damit er weiß, welche Semantik das POI hat.

<img src="/remuslazar/EVPlugFinderPublic/blob/master/img/set-origin-ng-1.png?raw=true" width="45%">
<img src="/remuslazar/EVPlugFinderPublic/blob/master/img/set-origin-ng-2.png?raw=true" width="45%">

### Features

* Neues Segmented Control, der Benutzer kann sich für eine der beiden Möglichkeiten entscheiden
* Description Text: die gewählte Funktion wird beschrieben.
* Im "entlang der Route" Modus wird die Möglichkeit, die aktuelle Position auszuwählen, deaktiviert

#### Beschreibungs-Text ist dynamisch

Beschreibungs-Test ist dynamisch, hier wird im "entlang der Route" Modus auch kommuniziert, welches Punkt für den Routen-Ursprung verwendet wird.

<img src="/remuslazar/EVPlugFinderPublic/blob/master/img/set-origin-ng-3.png?raw=true" width="45%">

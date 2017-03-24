# Wie kann die Route zu einer Ladestation berechnet werden?

Dafür gibt es mehrere Möglichkeiten.

## Direkt in der App

Die schnellste Route kann direkt in der App als Overlay angezeigt werden (mit dem "Auto-Symbol" in der Annotation)

![](https://raw.githubusercontent.com/remuslazar/EVPlugFinderPublic/master/img/simulator_route_to.jpg)

Mit dem Pfeil kann mit Apple Maps direkt dorthin navigiert werden.

## Und was ist mit Google Maps?

### User Activity Feature

Die App setzt die aktuell ausgewählte Ladestation systemweit als aktuelle "User Activity". Apps, welche mit einer Adresse bzw. Koordinaten etwas anfangen können, nutzen diese Info. Im Beispiel von Google Maps, einfach via Multitasking zu der Google Maps Applikation wechseln, unten wird bereits vorgeschlagen, die Route dorthin zu berechnen:

![](https://raw.githubusercontent.com/remuslazar/EVPlugFinderPublic/master/img/iphone_google_maps.jpg)

Apple Maps nutzt diese Info ebenfalls, dort wird sogar die zuletzt angesehene Ladestation auch dann vorgeschlagen, wenn man Apple Maps z.B. neu startet oder wenn man gar nicht von der App EVPlugFinder dorthin wechselt. Das sieht dann so aus.

Anmerkung: Aldi Süd ist die Ladestation, welche zuletzt in EVPlugFinder ausgewählt worden ist.

![](https://raw.githubusercontent.com/remuslazar/EVPlugFinderPublic/master/img/iphone_activity_maps.jpg)

Es liegt also an Google Maps, dass das dort nicht so schön dargestellt wird, vielleicht kommt das ja mit einem Update..
### Aktuelle Ansicht in der App

![Filter Screenshot](https://raw.githubusercontent.com/remuslazar/EVPlugFinderPublic/master/img/Filter_Screenshot_ohne_anmeldung.png)

### Status Quo

Die Filterung in der App wurde seit Build29 wie [hier beschrieben](https://github.com/remuslazar/EVPlugFinderPublic/wiki/Filter-im-Build-29) geändert, sodass die u.g. Probleme dadurch adressiert und gelöst wurden.

### Probleme

- Filter Title "Ohne Anmeldung" ist Irre führend, das suggeriert dem User, dass man sich für das Laden irgendwie anmelden müsste, was nicht die Semantik entspricht
- Die Filter Optionen "Ohne Anmeldung" und "Mit Ladekarte" sind aktuell mit logisch ODER verknüpft, alle anderen jedoch mit UND, was zusätzlich für Verwirrung sorgt
- aktuell bekommt man alle Ladestationen, wenn alle Filter AUS sind, weil dann gar keine Filterung vorgenommen wird. Jedoch ist wegen der ODER Verknüpfung der Filter (s.o.) die Ergebnismenge größer, wenn man die beiden Filter gemeinsam aktiviert, was der User u.U. nicht so erwartet.

### Filter Optionen in der Going Electric API

Übersicht der Filter-Optionen aus der API und die Zuordnung zu dem jew. Filter in der App. 

| Parameter     | Filter              | Beschreibung                                    |
| :------------ | :------------------ | :---------------------------------------------- |
| barrierfree   | Ohne Anmeldung      | nur Ladepunkte, die ohne Vertrag mit den üblichen Mittel - Bargeld, EC. o. Kreditkarte, beliebige RFID-Karte - nutzbar sind, boolescher Wert |
| chargecards   | Mit Ladekarte       | es können mehrere Zugangskarten-IDs angegeben werden, csv list |
| freecharging  | Laden kostenlos     | nur kostenlose Ladepunkte, boolescher Wert      |
| open_now      | Jetzt geöffnet      | nur Ladesäulen, die jetzt nutzbar sind (oder für die noch keine  Informationen zu Öffnungszeiten vorliegen), boolescher Wert |
| min_power, plugs | Nur Schnelllader | Anschlussarten, Leistung der Anschlüsse |

### Beispiele

| Ladestation                     | chargecards | barrierfree | freecharging |
| :------------------------------ | :---------: | :---------: | :----------: |
| [Aldi Süd](http://www.goingelectric.de/stromtankstellen/Deutschland/Stuttgart/ALDI-Sued-Galileistrasse-7/8928/)                        | | x | x |
| [Nationalparkzentrum Ruhestein](http://www.goingelectric.de/stromtankstellen/Deutschland/Baiersbronn-Seebach/Nationalparkzentrum-Ruhestein-Schwarzwaldhochstrasse-2/5742/)   | | | |
| [EnBW Ladesäule](http://www.goingelectric.de/stromtankstellen/Deutschland/Stuttgart/EnBW-Ladesaeule-Theodor-Heuss-Strasse-2A/2791/) | x | |

### Statistiken

Für die folgende Statistik wurde einfach ein Punkt ausgewählt (`lat=48.561489&lng=8.22186`) und aus den Queries lediglich die Anzahl der Ladepunkte verwertet.

| Filter         | Prozent |
| -------------- | ------- |
| ohne Filter    | 100 %   |
| barrierfree    | 43,2 %  |
| NewMotion      | 33,0 %  |
| barrierfree+newMotion | 73,6 % |

Aus dem o.g. ergibt sich, dass gut 1/4 der Ladestationen weder "barrierefrei" sind noch mit der NewMotion Karte benutzt werden können.

### Anmerkungen

#### Ladestation "Nationalparkzentrum Ruhestein"

Aus der Beschreibung des POIs: Ladekarte vor Ort während der Öffnungszeiten des Nationalparkzentrums.

Weitere Ladestationen, die auch in der Form getagged sind:

- "Nur für Restaurant Gäste"
- "Nur nach vorherigen Anmeldung nutzbar"
- "Nutzung auf Anfrage"

Diese werden aktuell nur dann angezeigt, wenn man die Filter Optionen "barrierfree" und "chargecards" deaktiviert. Aus diesem Grunde kann man diese beide Filter-Optionen nicht "vereinen".

## Weiterführende Informationen

### Änderung der API am 7.3.2017

> Liebe API-Nutzer,
> 
> ich möchte eine Änderung ankündigen, die die Funktionsweise des Filters betrifft.
> 
> Aktuell werden Einträge zurückgegeben, die alle Suchkriterien erfüllen. Im Verzeichnis handhaben wir das ähnlich, bis auf die Punkte networks, chargecards und barrierfree. Bei Kombination dieser Punkte, werden alle Einträge angezeigt, die eines der Kriterien erfüllen.
> 
> Zum Beispiel, alle Ladesäulen eines Anbieters (oder alle mit einer bestimmten Zugangskarte nutzbaren Säulen) plus alle Ladesäulen, die ohne spezielle Zugangskarte / Registrierung (barrierfree) nutzbar sind.
> 
> Mit dieser Änderung, wird dies bei der API auch so gehandhabt.
> 
> Falls diese Änderung zu Problemen mit bestehenden Anwendungen führen sollte, bitte ich um eine kurze Rückmeldung. Sonst werde ich sie Ende der Woche umsetzen.
> 
> Das Update wird noch eine weitere Änderung mit sich bringen. Aktuell kann man Detailinformationen von bis zu 10 Einträgen auf einmal abrufen. Künftig wird es noch eine Liste mit reduzierten Details geben - ähnlich wie bei der Suche nach Umkreis oder Kartenausschnitt, der man bis zu 100 IDs übergeben können wird.

### Links

- [Going Electric API Dokumentation](http://www.goingelectric.de/stromtankstellen/api/dokumentation/)
- [Forum Beitrag API: Filterung nach „barrierefrei“ und „Ladekarten X,Y“](http://www.goingelectric.de/forum/goingelectric-stromtankstellen/api-filterung-nach-barrierefrei-und-ladekarten-x-y-t22424.html#p488855)
- [Antwort von @graefe im GE Forum](http://www.goingelectric.de/forum/ladesaeulen-status/neue-ladestationen-finder-app-fuer-ios-t20449-270.html#p493901)
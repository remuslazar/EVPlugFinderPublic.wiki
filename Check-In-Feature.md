# Abstract

Das neue Feature erlaubt sowohl die Anzeige als auch die Erstellung von sog. "Ladelogs", hier "Check-Ins" genannt, in der App.

## Ziele

* Der Benutzer soll automatisch, über für ihn interessante Vorgänge, informiert werden (per Push)
* Usability: die Erstellung eines neuen Check-Ins sollte schnell und intuitiv ablaufen (Einhand-Bedienung, unter 10 Sekunden)


## Klingt cool, wie geht das?

### Favoriten einrichten

Man kann bis zu 20 regelmäßig angefahrene Ladestationen als Favoriten markieren. Die Favoriten können in der App verwaltet werden.

![Favoriten](https://raw.githubusercontent.com/remuslazar/EVPlugFinderPublic/master/img/Favorites%20View.png)

### Ladestation besuchen

Wenn man eine Ladestation besucht, welche als Favorit eingerichtet worden ist, erkennt das iPhone den Aufenthalt und meldet den folgenden Hinweis:

![iPhone Notification](https://raw.githubusercontent.com/remuslazar/EVPlugFinderPublic/master/img/Notification.png)

Apple Watch Benutzer sehen das direkt auf der Watch:

![Apple Watch Location Notification](https://raw.githubusercontent.com/remuslazar/EVPlugFinderPublic/master/img/Apple%20Watch%20Notification.png)

Mit einem einzigen Klick kann man einen Check-In Log erstellen, sofern das erfolgreich war.

In anderen Fällen (z.B. Ladesäule defekt) oder dann, wenn man einen Kommentar zu dem Check-In hinterlassen will, bietet sich das erweiterte Check-In Interface in der App an:

![Check-In](https://raw.githubusercontent.com/remuslazar/EVPlugFinderPublic/master/img/Check-In.png)

Hier kann man weitere Parameter einstellen sowie einen Kommentar hinterlassen.

## Anzeige des Check-In Logs in der App

In der Detail-View wird der letzte Check-In angezeigt

![ChargePoint Detail View](https://raw.githubusercontent.com/remuslazar/EVPlugFinderPublic/master/img/ChargePoint%20Detail%20View.png)

### Mit einem Klick kann man die vollständige Liste anzeigen

![Check-In Log](https://raw.githubusercontent.com/remuslazar/EVPlugFinderPublic/master/img/Check-In%20Log.png)

### Push

Wenn ein neuer Check-In erstellt wird, erhalten Benutzer automatisch eine Push-Nachricht:

![Push Apple Watch](https://raw.githubusercontent.com/remuslazar/EVPlugFinderPublic/master/img/Push%20Apple%20Watch.PNG)

## FAQ

### Technisches

Q: _Warum werden nicht auch bestehende Ladelogs aus dem GE-Verzeichnis angezeigt?_

A: Weil es dafür noch keine API gibt, mit welcher man an die Daten ran kommt.

---

Q: _Warum werden die Ladelogs nicht im GE-Verzeichnis angezeigt?_

A: Aus dem gleichen Grund. Weil es dafür noch keine API dafür gibt.

---

Q: _Ladelogs aus dem GE-Verzeichnis anzeigen und dort automatisiert übermitteln? Technisch möglich, wann??_

A: Das ist technisch möglich und auch so vorgesehen. **Sobald das GE-Verzeichnis hier entsprechende Schnittstellen bietet**, wird man die Ladelogs in beiden Richtungen synchronisieren können. Bedeutet also konkret, die Check-Ins, welche die App Benutzer mit dem iPhone gemacht haben, werden ins GE-Verzeichnis eingespielt sowie dortige Einträge für die Benutzer der App verfügbar gemacht. Und das auch mit Push!!

---

Q: _Warum hat man parallel eine weitere Infrastruktur aufgebaut, wo die Check-Ins, welche mit dem iPhone z.B. getätigt werden, gespeichert werden?_

A: Weil das sowieso aus 3 Gründen notwendig gewesen wäre:

1. Die App will "Registry agnostic" sein, bedeutet also, dieses Feature sollte unabhängig von der eingestellten Datenbank/API Endpunkt funktionieren

2. Die Benutzer erwarten heutzutage Push. Mit einer simplen API, womit man die Ladelogs aus der GE-Datenbank per Pull abfragt, kann Push nicht effizient implementiert werden. Die aktuell von der App genutzte Datenbank-Engine erlaubt sog. "Stored Queries" auf dem Server, wobei der Server dann automatisch Push-Nachrichten an das jeweilige Endgerät zustellt, sobald eine Bedienung zutrifft (z.B. neuer Ladelog für die eigenen Favoriten)

3. Es ist geplant, dass dieses Feature später erweitert wird, sodass z.B. auch "Belegungsinfos" direkt aus der Ladestation selbst, eingebunden werden. V.a. neuere Ladestationen (z.B. Tripple Charger von z.B. ABB) haben entsprechende Schnittstellen und verfügen bereits über eine Internet-Anbindung (welche auch für die Fernwartung verwendet wird).

---

### Datenschutz

Q: _Speichert die App meine Benutzerdaten, z.B. E-Mail Adresse bei einem Check-In?_
 
A: Nein, die App bekommt lediglich einen anonymisierten Identifier für den User, welcher keine Rückschlüsse auf die z.B. E-Mail Adresse oder weitere persönlichen Daten ermöglicht.

Benutzer können jedoch einen sog. "Nickname" konfigurieren, was dann öffentlich bei dem jew. Eintrag angezeigt wird. Der Name kann durch den Benutzer auch jederzeit geändert oder gelöscht werden, was auch sofort wirksam wird (auch für ältere Einträge des Benutzers).

---

Q: _Muss ich dem iPhone das Location Tracking in Hintergrund erlauben?_

A: Nein, das ist nicht notwendig. Das iPhone zeigt lediglich die Meldung, dass man dort angekommen ist und präsentiert dem User die entsprechenden Actions. Erst wenn der User auf eine der Actions klickt (z.B. Check-In erstellen), wird die App von dem Aufenthalt erfahren und die weitere Verarbeitung starten.

---
 
### Akkulaufzeit

Q: _Braucht das Location Tracking mehr Energie als sonst?_

A: Nein, die App nutzt das sog. "Region Monitoring", was das iPhone sowieso mit Hilfe der speziellen Hardware (M7 Co-Prozessor) erledigt, das alles hat kaum einen signifikanten Einfluss auf die Batterielaufzeit.
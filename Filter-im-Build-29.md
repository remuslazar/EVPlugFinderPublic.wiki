## Motivation und Hintergrund

Der User will eigentlich immer die Ladestationen finden, die er auch nutzen kann. Wenn er beispielsweise 2 Karten hat, so will er die Stationen finden, wo er mit den Karten laden kann. Die Ladestationen, wo man keine Karte benötigt (Aldi etc.) sollen auch grundsätzlich immer angezeigt werden.

### Schlussfolgerungen

Daher macht eine Abfrage, wo man mit bestimmten Zugangskarten laden kann, jedoch ___ohne die Ladestationen anzuzeigen, wo man gar keine Karte benötigt___, nicht viel Sinn in der App. Diese Art von Abfragen kann man ja weiterhin über die Going Electric Website durchführen, das sind eher Spezialfälle, die man _nicht mit der App abdecken will_.

## Änderungen

- Filter "Ohne Anmeldung" wurde ersetzt durch den neuen Filter "Zugangssystem". Sobald der Filter aktiviert ist, greift automatisch der "Ladekarten Filter", sofern Ladekarten konfiguriert sind.
- Ladestationen, die als "barrierefrei" sind (früher mit dem Filter "Ohne Anmeldung" gefiltert) sind grundsätzlich immer in der Ergebnismenge enthalten (s.o.)

## F&A

F: Warum wird der Filter "Zugangssystem" überhaupt benötigt?

A: Der Filter wird benötigt weil sonst Ladestationen, die als "nicht barrierefrei" getagged sind und auch keinem Ladeverbund angehören, nicht angezeigt werden würden. Siehe dazu auch [Anzeige Filter](https://github.com/remuslazar/EVPlugFinderPublic/wiki/Anzeige-Filter)

## Screenshots

### Filter aus

![Filter Build 29](https://raw.githubusercontent.com/remuslazar/EVPlugFinderPublic/master/img/Filter_build_29_1.png)

### Filter AN, keine Ladekarten konfiguriert

![Filter Build 29](https://raw.githubusercontent.com/remuslazar/EVPlugFinderPublic/master/img/Filter_build_29_2.png)

### Filter AN, mit 1 Ladekarte

![Filter Build 29](https://raw.githubusercontent.com/remuslazar/EVPlugFinderPublic/master/img/Filter_build_29_3.png)
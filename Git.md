***!!! Atom erkennt Submodule nicht als Repository => Ergänzung hinzufügen, alle Befehle im Terminal ausführen!!!***

# Git klonen/Repository auschecken
Wenn ein neues Projekt gestartet wird, muss das Repository von Git zunächst geklont werden. *(Das ist nur beim aller ersten mal nötig)* <br>
Dazu geht man wie folgt vor:
1. Terminal in dem Ordner öffnen, in den das Projekt geklont werden soll.
2. Im Terminal folgenden Befehl eingeben:
```shell
git clone --recurse-submodules /pfad/zum/repository
```
Beispiel für das Projekt Crazyswarm:
```shell
git clone --recurse-submodules https://github.com/pPatrickK/crazyswarm.git
```
Den Pfad findest du im gewünschten Git-Projekt unter `Clone or Download` und kannst diesen einfach kopieren.<br>

![Pfad vom Git klonen](https://github.com/pPatrickK/GuideBook/blob/master/GitPfadClone.png)
*Den Pfad von dem Repository auswählen, das geklont werden soll.*<br><br>

Danach wird in den *crazyswarm* Ordner gewechselt, der den gewünschten Git-Klone enthält, und Atom in dem Pfad geöffnet:
```shell
cd crazyswarm
atom .
```
Alle weiteren Schritte (git pull, push, add, fetch, etc.) werden in Atom selbst angewendet.<br>

# Neuen Branch anlegen/ bereits vorhandenen Branch auschecken
## Im Terminal
Zunächst wird wieder über das terminal in den gewünschten Ordner gewechselt (oder in dem gewünschten Ordner ein Terminal gestartet).
Um nun einen neuen Branch anzulegen und zu diesem zu wechseln wird folgender Befehl eingegeben:
```shell
git checkout -b <Name des Branches>
```
Ist der Branch bereits vorhanden und soll nur ausgecheckt werden, werden folgende Befehle eingegeben:
```shell
git fetch
git checkout <Name des Branches>
```
*(Die Namen der schon vorhandenen Branches können im Git Repository unter `branches` eingesehen werden.)*<br><br>
Danach kann wieder Atom gestartet werden:
```shell
atom .
```
und unten rechts in Atom sollte nun der Branch mit dem gewünschten Namen stehen.
## In Atom
Um in Atom einen Branch anzulegen geht man, wie in der folgenden Abbildung gezeigt, vor:
![Branch anlegen in Atom](https://github.com/pPatrickK/GuideBook/blob/master/BranchAnlegenAtom.png)
*Einen Branch in Atom anlegen*

# add und commit von Änderungen
Wurden Änderungen am Programmcode vorgenommen, sollten diese in Regelmäßigen Abständen auch ins Git geladen werden *(spätestens am Ende eines jeden Arbeitstages)*. Dazu müssen diese zunächst geaddet und commited werden:

![Add and Commit](https://github.com/pPatrickK/GuideBook/blob/master/GitAddCommit.png)
*Add und Commit von geänderten Daten*<br><br>

Links oben in der Abbildung sind die geänderten Dateien zu sehen. Diese können einzeln ausgewählt werden und mit <ENTER>  einzeln in die `staged Changes` Ebene gebracht oder durch klicken auf den Button `Stage All` alle Änderungen auf einmal geaddet werden *(es werden all die Dateien ausgewählt die zu diesem Zeitpunkt geaddet, commited und gepusht werden sollen)*. In der rechten Abbildung ist zu erkennen, dass zwei der drei Dateien geaddet und mit dem Kommentar  "Testcommit" versehen wurden *(der Kommentar gibt Info darüber, welche Änderungen vorgenommen wurden und sollte sinnvollen Text enthalten)*. Durch betätigen des darunter ligenen Buttons werden die Änderungen commited und können danach ins git gepusht werden.

# push, pull, fetch
Nun sind die Änderungen also bereit für den upload. Dazu klickt man auf `Push` Button, wie in der nächsten Abbildung gezeigt *(dieser befindet sich unten rechts in Atom)*:
![PushPullFetch](https://github.com/pPatrickK/GuideBook/blob/master/GitPushPullFetch.png)<br>
*Push der Änderungen*<br><br>
Je nachdem, welcher Status gerade vorliegt, steht dort:
- Push        *(Die geänderten Daten werden ins Git geladen)*  
- Pull        *(Die lokale Version wird aktualisiert, auf die Verion aus dem Git)*
- Fetch       *(Die lokale Version wird aktualisiert, auf die Version aus dem Git, solange keine Merge-Fehler vorliegen)*
- Force Push  

Die jeweil anderen Status können durch einen Rechtsklick auf den Button angezeigt werden.


# Links zu Tutorials 

[Tutorial zum durchlesen](https://rogerdudler.github.io/git-guide/index.de.html)<br>
[Tutorial zum selber ausprobieren](https://learngitbranching.js.org/)



# Die wichtigsten Befehle:
eingebaute git-GUI: ```gitk``` ins Terminal eingeben.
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
Siehe [Branch anlegen in Atom]:(Branch anlegen in Atom).
## In Atom
Um in Atom einen Branch anzulegen geht man, wie in der folgenden Abbildung gezeigt, vor:
![Branch anlegen in Atom](https://github.com/pPatrickK/GuideBook/blob/master/BranchAnlegenAtom.png)
*Einen Branch in Atom anlegen*














***!!!Ist noch in Arbeit und es wird noch nicht für die Richtigkeit garantiert!!!***


[Tutorial für git](https://rogerdudler.github.io/git-guide/index.de.html)

# Repository auschecken
Wenn ein neues Projekt gestartet wird, muss das Repository von Git zunächst geklont werden. *(Das ist nur beim aller ersten mal nötig)* <br>
Dazu geht man wie folgt vor:
1. Terminal in dem Ordner öffnen, in den das Projekt geklont werden soll.
2. Im Terminal folgenden Befehl eingeben:
```shell
git clone --recurse-submodules /pfad/zum/repository
```
Den Pfad findest du im git unter `Clone or Download` und kannst diesen einfach kopieren.<br>

![Abbildung1](https://github.com/pPatrickK/GuideBook/blob/master/gitScreenshot.png) *Abbildung1: Repository-Pfad vom Git kopieren*

# add & commit
Wenn Änderungen am Code oder anderen Dateien vorgenommmen wurden, müssen diese früher oder später wieder in das ursprüngliche Repository hochgeladen werden. Dazu dienen die Befehle `add` und `commit`.
```shell
git add <Dateiname>
```
oder
```shell
git add *
```
*`add *` fügt alle Änderungen hinzu, während `add <Dateiname>` nur die Änderungen der angegebenen Datei hinzufügt.*
Mit `commit` werden 







# Die wichtigsten Befehle:
eingebaute git-GUI: ```gitk``` ins Terminal eingeben.
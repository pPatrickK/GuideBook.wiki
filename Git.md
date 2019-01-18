<span style="color:red">some **This is Red Bold.** text</span>
<span style="color:red"> ***!!!Ist noch in Arbeit und es wird noch nicht für die Richtigkeit garantiert!!!*** </span>


[Tutorial für git](https://rogerdudler.github.io/git-guide/index.de.html)

# Repository auschecken
Wenn ein neues Projekt gestartet wird, muss das Repository vom git zunächst geklont werden. *(Das ist nur beim aller ersten mal nötig)* Dazu geht man wie folgt vor:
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
Damit für Versuche kein lauffähiges Projekt zerstört wird, macht es Sinn für jeden Mitarbeiter des Projekts einen eigenen Ordner anzulegen.
Das geht wie folgt:
1. den Ordner Dokumente öffnen
2. in dem Ordner ein neues Terminal öffnen (im Ordner Rechtsklick "In Terminal öffnen")
3. ```shell
   mkdir crazyswarm<Name>
   git clone --recurse-submodules https://github.com/pPatrickK/crazyswarm
   cd crazyswarm
   . build.sh
   atom .

Zusätzlich muss noch der `vicon_sdk` Ordner vom Desktop in folgenden Pfad kopiert werden:
`~/crazyswarm/row_ws/src/externalDependencies/libmotioncapture/externalDependencies`
<br>***Wichtig: `. build.sh` kompiliert den Code und muss daher immer ausgeführt werden, wenn in einem C-file etwas geändert wurde.***

Um den Stand für die neuen BLDC Drohnen auszuchecken am besten wie folgt vorgehen:
1. ```shell
   git clone https://github.com/pPatrickK/crazyswarm       
   cd crazyswarm
2. ```shell
   git checkout bldc_drone
3. ```shell
   ./build.sh

Vicon SDK ist dort als Submodul hinterlegt und muss nicht mehr von Hand eingefügt werden.    
**Wenn während des build.sh Vorgangs ein Fehler aftritt, den  Befehl `export CSW_PYTHON=python` in die Konsole eintippen und erneut  ausführen.**
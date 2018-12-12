Damit für versuche kein lauffähiges Projekt zerstört wird, macht es Sinn für jeden Mitarbeiter des Projekts einen eigenen Ordner anzulegen.
Dabei geht man wie folgt vor:
1. den Ordner Dokumente öffnen
2. in dem Ordner ein neues Terminal öffnen (im Ordner Rechtsklick "In Terminal öffnen")
3. ```shell
   mkdir crazyswarm<Name>```
4. ```shell
   git clone --recurse-submodules https://github.com/pPatrickK/crazyswarm```
5. ```shell
   . build.sh``` (dient zum kompilieren des Codes. Immer ausführen, wenn ein C-File geändert wurde)
6. ```shell
   atom .```
1. in den eigenen Ordner gehen crazyswarm/<Name/>
2. ein Terminal in dem Ordner öffnen (rechtsklick in den Ordner "In terminal öffnen")
3. `cd crazyswarm/`
4. `. setup.sh`
5. \<strg\>+\<shift\>+t _(öffnet neuen Tab im Terminal)_ und Tabs am besten trennen, also zwei Fenster daraus machen. Das erste ist dafür da, um immer den Server zu starten - wie gerade getan - und das zweite für Interaktionen.

im zweiten Terminal:
1. `. jump_to_scripts.sh`
2. `python chooser_tilted.py` _(öffnet den crazyfly Chooser, wo die Drohnen ausgewählt werden können)_
chooser wieder schließen

Dann im ersten Terminal:
1. `. start_server_uncontrolled.sh` _(Drohne muss zu diesem Zeitpunkt bereits an sein und auf dem Vicon Rechner mit Vicon bereits getrackt sein. Drohne muss sich an der für sie vorgesehenen Ursprungsposition befinden. Die Position kann unter /crazyswarm/ros_ws/src/crazyswarm/launch/allCrazyflies.yaml nachgeguckt werden)_

Controller starten, um Drohne manuell zu fliegen:
im zweiten Terminal
1. `python Controller.py`
Fenster öffnet sich. In das Fenster reinklicken
Befehle:
\<s\> für starten 
\<l\> für landen

Drohne fliegt dann zu der jeweils gesetzten höhe

Werte ändern:
Ziffernblock: <br>
	\<8\> erhöht die Höhe um 10cm <br>
	\<2\> senkt die Höhe um 10cm <br>
	\<4\> ändert die horizontalen Parameter um 10cm oder 50cm nach links <br>
	\<6\> ändert die horizontalen Parameter um 10cm oder 50cm nach rechts <br>
	\<+\> erhöht die MovingTime (Zeit, in der die Drohne 1m zurück legt) <br>
	\<-\> verringert die MovingTime <br>

Pfeiltasten:
 	Bewegung in Y- und X-Richtung <br>
	hoch/runter für Y-Richtung <br>
	links/rechts für X-Richtung <br>

***!!!Achtung!!! einmal dücken heißt, die Drohne bewegt sich einmal in die Richtung für das vorgegebene Intervall. Wenn also öfter gedrückt wird, fliegt die Drohne die addierte Distanz in die vorgegebene Richtung***


***!!!Fenster nach der Benutzung mit \<ESC\> schließen, da die Werte sonst erhalten bleiben und beim nächsten Programmstart die Drohne sofort versucht die angegebene Position anzufliegen.***

Erfahrungswerte:
max. ca. 1,5s/m
1. Das System kalibrieren
2. Alle Drohnen richtig ausrichten und mit Akkus versehen
3. Am Vicon PC auf den linken Bildschirm eine _3D Perspective_ ziehen (diese kann unter _Window > New floationg workspace_ ausgewählt werden). <br>
***(Sollen die Rays ebenfalls angezeigt werden, kann mit <F7> ein Optionsfenster geöffnet werden und dort diese unter `Camera Rays > all` aktiviert werden.)***<br>
Im unteren Bereich muss für die Drohnen _Quadcopters > All > Quadcopters_ ausgewählt sein, sodass die entsprechenden Objekte am linken Rand in Vicon unter "Subjects" ausgewählt werden können. Dort müssen cf1 - cf26 markierte werden, klt2 für die Kiste, die herumfährt und moroKopf.<br>

## Neue Show
Am linken PC den Ordner crazyswarmPatrickK öffnen und da wie gewohnt in den Unterordner srcipt mit `. jump_to_scripts.sh` navigieren. Dort muss lediglich - nachdem der Server gestartet wurde - `python mqtt_client.py` ausgeführt werden. Das ist alles!

## Alte Show
Danach auf dem PC noch VisualStudio öffnen und da (meist unter "Zuletzt verwendet") _ClassicConsoleAll1.sln_ auswählen.
4. Am mittleren PC ein Terminal in _/home/flw/Dokumente/matthias.fey.cuda_ öffnen und in diesem folgende Befehle ausführen:

```shell
. to_path.sh
cd drone_gnn/examples
```
Später wird in diesem Terminal (wenn der Server schon läuft) `python demo.py` ausgeführt.<br>

5. Am linken PC wird - wie gewohnt - in den Ordner _/home/flw/Dokumente/crazyswarmShow/crazyswarm_ navigiert und dort werden drei Terminals geöffnet. Im linken Terminal `. setup.sh` ausführen und in den rechten beiden `. jump_to_scripts.sh` ausführen. Im ganz rechten Terminal wird dann mit `cd DroneCommander/mqtt_client_scripts/` in den mqtt Ordner navigiert, um in diesem später `. enter_the_matrix4_local.sh` auszuführen.<br>
Im mittleren terminal wird dann der `python chooser_tilted.py` ausgeführt, um zunächst alle Drohnen mit "sysOff" schlafen zu legen und dann für den ersten Teil der Show die ersten vier Drohnen auszuwählen und dann mit "reboot" die vier ausgewählten Drohnen neu zu starten ***(!!!Wenn bei einer Drohne ein Timeout kommt, muss diese per Hand (also mit dem Schalter an der Drohne) neu gestartet werden!!!)***.<br>

6. Nun wird der Server mit `. start_server_uncontrolled.sh` im linken Terminal auf dem linken Computer gestartet.<br>
Auf dem mittleren Rechner wird nun `python demo.py` gestartet und auf dem rechten PC (Vicon PC) das Programm in Visual Studio. Zu letzt wird für die erste Show dann noch `python demo.py` im mittleren Terminal auf dem linken PC ausgeführt. (Die Drohnen fliegen selbstständig ihre Show und dann zurück zur Startposition).<br>
Danach den Server wieder anhalten und (nicht zwängsläufig) die beiden MQTT-Terminals auf dem mittleren und dem rechten PC.

7. Für den zweiten Teil der Show zunächst alle Drohnen auswählen (und rebooten). Dann den Server wieder starten und auf dem mittleren Terminal auf dem linken PC `python mqtt_client.py` starten. Auf dem rechten Terminal des PCs dann `. enter_the_matrix4_local.sh` auszuführen.<br>
Wenn die Drohnen dann zurück sollen, im mittleren Terminal des linken PCs, das Programm anhalten und in diesem `python hoverTable_4return.py` ausführen, damit die Drohnen zurück zur Startposition fliegen.


FINITO
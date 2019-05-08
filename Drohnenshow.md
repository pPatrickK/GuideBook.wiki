1. Das System kalibrieren
2. Alle Drohnen richtig ausrichten und mit Akkus versehen
3. Am Vicon PC auf den linken Bildschirm eine _3D Perspective_ ziehen (diese kann unter _Window > New floationg workspace_ ausgewählt werden). <br>
Im unteren Bereich muss für die Drohnen _Quadcopters > All > Quadcopters_ ausgewählt sein, sodass die entsprechenden Objekte am linken Rand in Vicon unter "Subjects" ausgewählt werden können. Dort müssen cf1 - cf26 markierte werden, klt2 für die Kiste, die herumfährt.<br>
Danach auf dem PC noch VisualStudio öffnen und da (meist unter "Zuletzt verwendet") _ClassicConsoleAll1.sln_ auswählen.
4. Am mittleren PC ein Terminal in _/home/flw/Dokumente/matthias.fey.cuda_ öffnen und in diesem folgende Befehle ausführen:

```shell
. to_path.sh
cd drone_gnn/examples
```
Später wird in diesem Terminal (wenn der Server schon läuft) `python demo.py` ausgeführt.


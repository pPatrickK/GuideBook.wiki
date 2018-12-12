Im Programmcode angeben, welche Daten gelogt werden sollen:
Dazu eine `LOG_GROUP` erstellen (bsp. /crazyflie-firmware/src/modules/src/controller_mellinger.c ganz unten im Code)
```java
LOG_GROUP_START(<key_group>)
LOG_ADD(<Datentyp>,<sub_key_list>,&<Variablen Name>)
LOG_GROUP_STOP(<key_group>)
```
bsp.:
```java
LOG_GROUP_START(ctrlMel)
LOG_ADD(LOG_FLOAT,rolld,&roll_desired)
LOG_GROUP_STOP(ctrlMel)
```

(Speichern und nochmal mit ". build.sh" compilieren)


SD-Karte mit PC verbinden und alle LOG-files löschen, außer config.txt
config.txt muss die Daten enthalten, die gelogt werden sollen.
Dazu <key_group.sub_key_list> in config.txt eintragen (key_group usw. siehe crazyflie-firmware/tools/usdlog/analyze_log_data.py)

SD-Deck an die Drohne stecken
SD-Karte einstecken, bevor die Drohne mit Strom versorgt wird.

LOG-Daten auswerten
Die Log-Daten der SD-Karte in den Ornder /crazyswarm<Name>/crazyswarm/crazyflie-firmware/tools/usdlog kopieren
dann ein Terminal in dem Ordner öffnen
```python
python3 analyze_log_data.py -f <Name des Log-files>
```
bsp python3 analyze_log_data.py -f log06
im Terminal wird gefragt plot ...? (alle Gruppen, die man plotten möchte mit [Y] bestätigen oder einfach alle Gruppen mit [Y] bestätigen)
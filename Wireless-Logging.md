# Wireless Logging

Genutzt wird das cf_logging ROS package. Ermöglicht die Speicherung von speziellen Log Variablen in CSV Dateien.
Gefunden wird es unter dem Pfad `crazyswarm/ros_ws/src/cf_logging` im Crazyswarm Projekt.

## Nutzung
Folgende Zeilen in `ros_ws/src/crazyswarm/launch/hover_swarm.launch` auskommentieren/hinzufügen:

```
 <node pkg="crazyswarm" type="crazyswarm_server" name="crazyswarm_server" output="screen" >  
    <rosparam>  
            genericLogTopics: ["log1", "log2", ...] # ROS Topics zum Publishen der Log Variablen  
            genericLogTopicFrequencies: [10]  # Frequenz in ms  
            genericLogTopic_log1_Variables: ["log_group.log_variable", ...]  # Log Variablen die der CF bekannt sind, wie z.B. "stabilizer.x"  
            enable_logging: True  
         </rosparam>  
      </node>  
      <include file="$(find cf_logging)/launch/cf_logging.launch" />  
```
Dann Crazyswarm Projekt standardmäßig mit `./build.sh` kompilieren.  
Daten werden unter `ros_ws/src/cf_logging/data` gespeichert. Dabei wird für jedes Log ein Ordner mit aktuellem Datum und Uhrzeit erstellt.  
Bei jedem Neustart der Drohne wird eine neue Log Datei angelegt.  


**_Info:_** Wenn Crazyflie Server mit einer Fehlermeldung der Art:  
```
[log_data-6] process has died [pid 17089, exit code 1, cmd /home/flw/Dokumente/Crazyswarm_Master/crazyswarm/ros_ws/src/cf_logging/scripts/log_data.py __name:=log_data __log:=/home/flw/.ros/log/b9928ce4-7c15-11eb-acb3-509a4c5316eb/log_data-6.log].
log file: /home/flw/.ros/log/b9928ce4-7c15-11eb-acb3-509a4c5316eb/log_data-6*.log
```  
abstürzt, liegt eine alte Version des log_data.py Scripts vor. Dann muss folgende Zeile umgeändert werden:  
`allCFs = yaml.load(stream, yaml.FullLoader)`   
zu   
`allCFs = yaml.load(stream)`

## Erfahrungen  
* Je mehr Variablen geloggt werden, desto langsamer wird die Funkkommunikation. Also am besten nur zu Debugzwecken für wenige Drohnen aktiv nutzen, ansonsten können Ausfälle von Drohnen nicht ausgeschlossen werden. Zum Loggen von vielen Daten ist es besser, wenn die SD Karten Decks genutzt werden.
* Wenn Log Variablen falsch geschrieben werden in der `hover_swarm.launch` gibt es keine Fehlermeldung, sondern der Server wird einfach abstürzen.
* Pro ROS Topic funktionieren circa sechs Variablen die geloggt werden, danach stürtzt es in der Regel ab. Dann besser ein weiteres Topic nutzen.
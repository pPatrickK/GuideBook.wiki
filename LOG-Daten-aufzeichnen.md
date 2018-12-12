Im Programmcode angeben, welche Daten gelogt werden sollen:
Dazu eine `LOG_GROUP` erstellen (bsp. /crazyflie-firmware/src/modules/src/controller_mellinger.c ganz unten im Code)
```cpp
LOG_GROUP_START(<key_group>)
LOG_ADD(<Datentyp>,<sub_key_list>,&<Variablen Name>)
LOG_GROUP_STOP(<key_group>)
```
bsp.:
```cpp
LOG_GROUP_START(ctrlMel)
LOG_ADD(LOG_FLOAT,rolld,&roll_desired)
LOG_GROUP_STOP(ctrlMel)
```

```csharp
private void index(){
  MessageBox.Show("hello world");
}
``` 
(Speichern und nochmal mit ". build.sh" compilieren)
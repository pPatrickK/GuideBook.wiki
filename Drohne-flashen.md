Wenn an der Firmware Änderungen vorgenommen wurden, muss die Drohne neu geflashed werden, damit diese auch wirksam werden. Dazu geht man wie folgt vor:
1. Die Drohne mit Strom versorgen
2. Die Drohne durch betätigen des An-/Ausschalters ausschalten
3. Den An-/Ausschalter so lange gedrückt halten, bis eine der blauen LEDs der Drohne anfängt zu blinken, dann den Schalter zügig loslassen und darauf achten, dass die zweite LED auch beginnt zu blinken.
4. Ein Terminal in dem Ordner _crazyflie-firmware_ öffnen und folgendes eingeben
```shell
make
make cload
```
`make` compiliert die firmware, wenn keine Fehler aufgetreten sind, lädt `make cload` die Änderungen auf die Drohne.
Danach startet die Drohne selbstständing neu.
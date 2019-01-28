## 1.1 Kamerasystem kalibrieren

# Active Wand V2
Input: 3,6V 3A

Um die Kameras neu zu kalibrieren kann sowohl die Tracker- als auch Nexus Software
genutzt werden. Die folgenden Bilder zeigen eine Beispielkalibration in Nexus, jedoch
laufen diese Schritte in Tracker analog ab.
1. Auf der gesamten Hallenfläche die von den Kameras abgedeckt wird, müssen alle
Maker abgedeckt oder aus dem Bereich getragen werden. Außerdem ist
sicherzustellen, dass alle Türen und Fenster geschlossen sind, um ungewollte
Sonneneinstrahlung zu verhindern.
2. Als nächstes müssen die Kameras maskiert werden, um verbleidende Marker und
Geistermarker zu maskieren. Die werden nach diesem Schritt vom System nicht
mehr weiter beachtet. Um die Maskierung zu starten muss auf den in Abbildung 1
mit (I) markierten Knopf gedrückt werden. Eine neue Kameraansicht wird im
Hauptfenster erscheinen. Sobald sich dort nichts mehr verändert kann die
Maskierung durch einen weiteren Knopfdrück an selber Stelle abgeschlossen
werden.
3. Nach erfolgreicher Maskierung kann mit der eigentlichen Kalibrierung begonnen
werden, indem auf den in Abbildung 1 mit (II) markierten Knopf gedrückt wird. Es
empfiehlt sich den Ton des Computers zu aktivieren, um akustische Signale zu
bekommen, wann die Kalibrierung startet und beendet ist. Ansonsten leuchten die
LEDs der Kameras rot wenn sie noch nicht fertig kalibriert sind und andernfalls blau
bzw. violett.
Während des Kalibrierungsvorgangs muss mit dem in Abbildung 2 gezeigten
Kalibrierungsstab „ITEM_calibrationWand“ die Halle solange abgelaufen werden
bis alle Kameras genug Markerpunkte gesammelt haben. Dazu wird die Halle am
besten im normalen Schritttempo von außen nach innen abgelaufen und der Stab
wird währenddessen von links nach rechts vor dem Körper hergeschwungen.
Wenn alle Kameras genug Punkte gesammelt haben, rechnet das System eine
Weile. Ein akustisches Signal verrät im Anschluss, ob die Kalibration erfolgreich war
oder nicht. Deshalb ist es wichtig bei diesem Schritt den Ton des Computers
aktiviert zu haben, da einem dieser Fehler ansonsten unter Umständen nicht
auffällt.
4. Im Anschluss kann das in Abbildung 2 gezeigte „Active Wand v2“ in die Nähe des
auf den Hallenboden markierten Ursprungs gelegt und mit dem weißen Schalter
angeschaltet werden. Danach kann der in Abbildung 1 mit (III) markierte Knopf
gedrückt werden. Wenn im Hauptbildschirm der Stab gefunden wird kann durch
einen weiteren Knopfdrück der Ursprung gesetzt werden.
15. Um die genaue Position des Ursprungs zu bestimmen werden drei Marker auf
markierten Stellen am Boden gelegt. Ein Marker liegt im Ursprung, einer bei Y = 0
und weiter weg in X-Richtung und ein weiter in Y-Richtung und negativer X-
Richtung, um mit dem Kreuzprodukt eine Fläche aufspannen zu können. Diese
Marker müssen dann nachdem der in Abbildung 1 durch (IV) markierte Knopf
gedrückt wurde im Hauptfenster in derselben Reihenfolge wie sie gelegt wurden,
markiert und somit ausgewählt werden. Danach sollte der Ursprung richtig gesetzt
sein.
6. Wenn alle Schritte erfolgreich ausgeführt wurden, ist das System erfolgreich
kalibriert.

![Abbildung1](https://github.com/pPatrickK/GuideBook/blob/master/image.BEHATZ.png) *Abbildung1: Nexus Overfläche*

![Abbildung2](https://github.com/pPatrickK/GuideBook/blob/master/image.FJMNTZ.png) *Abbildung2: Kalibrierungsstäbe*

## 1.2 Neues Objekt einlernen
1. Zunächst Vicon Nexus schließen und dann Vicon Tracker öffnen *(das Einlernen mit Vicon Tracker ist wesentlicher einfacher, als mit Vicon Nexus)*
2. Die Drohne in den Ursprung legen *(genau ausrichten)*, wenn dies nicht schon getan wurde.
3. Die Drohne im Fenster markieren: dazu \<ALT\> gedrückt halten und dann mit der Maus *(linke Maustaste gedrückt halten)* eine Box um alle Tracker der Drohne ziehen.
4. Dann den Namen der neuen Drohne links im Textfeld, unten bei *Create Object*, eintragen. *(Lässt sich das Objekt nicht erzeugen, exisitert es bereits und muss zunächst gelöscht werden. Dazu Links in dem Verzeichnis nach dem Objekt suchen, Rechtsklick und *Delete Object*)*.
5. Das Objekt sollte nun wie folgt aussehen [Bild einfügen, von Object mit Verbinungslinienen]. Nun in dem Fenster irgendwo hinklicken *(nicht auf das Objekt. Das Objekt soll den Fokus verlieren)* und dann \<LEERTASTE\> drücken.
6. Das Objekt nun links im Verzeichnis auswählen und darunter auf *SHOW ADVANCED* klicken. [Bild einfügen].
7. Bei *Global Rotation* den kleinen Pfeil auswählen und *Set to Default* betätigen.
8. Bei *Global Position* die ersten Beiden Felder *(X-/Y-Werte)* auf Null setzen.
9. Am Schluss noch speichern *(\<STRG\>+\<s\>)*

Als nächstes muss das neu erzeugte Objekt noch in den Vicon-Ordner kopiert werden, damit Vicon Nexus dieses ebenfalls besitzt.
1. Zum Vicon-Ordner navigieren `/Dokumente/Vicon/Tracker3.x`
2. Das neu erzeugte Objekt in dem Ordner suchen und von dort in den Ordner `/Dokumente/Quadcopter` kopieren.

Danach Tracker schließen und Nexus wieder starten und dort zu der richtigen Session navigieren `Quadcopters/all/Quadcopter`. Nun können die gewünschten Objekte, wie gewohnt Links im Verzeichnis ausgewählt werden.





## 1.3 Best Practices
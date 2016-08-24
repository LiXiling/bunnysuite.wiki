Genereller Aufbau aller Tests:
* es gibt eine unabhängige Variable n, die spezifisch ist für einen Test (z.B. Anzahl von gezeichneten Objekten, Anzahl der gezeichneten Linien); beim Starten des Tests werden hierzu Minimal- und Maximalwerte sowie die Schrittweite übergeben
* es gibt außerdem eine abhängige Variable, das ist immer die Zeit, die ein Frame zum Rendern benötigt (in Sekunden)
* wir lassen die unabhängige Variable vom Minimal- bis zum Maximalwert laufen, erhöhen alle 10 Frames schrittweise, messen während der folgenden 10 Frames die Zeit, die zum Rendern benötigt wird, und loggen dann "UV-Zeit-Tupel", z.B. (2000, 0.11231)
* die Datenreihen der verschiedenen Frameworks werden jeweils pro Test in einem Diagramm miteinander verglichen

Tests sind Kombinationen von Flags. Hier werden alle Flags beschrieben. Es wird jeweils genau definiert, was in jedem Frame gezeichnet wird; n ist die unabhängige Variable. Wenn gar kein Flag definiert wird, ist das Standardverhalten so, dass n bewegungslose Bunnies mit der Textur wabbit_0 an der linken oberen Ecke gezeichnet werden.

Flags:
* "no_output": es wird gar nichts gezeichnet, aber die Berechnungen für alle anderen Flags werden durchgeführt.
* "random": Die Bunnies werden am Anfang an eine zufällige Stelle gesetzt. (Patrick, SDL)
* "teleport": Die Bunnies werden in jedem Frame an neue zufällige Stellen gezeichnet.
* "scaled": Die Bunnies werden am Anfang mit einem zufälligen Faktor zwischen 0.2 und 5.0 skaliert (x- und y-Achse unabhängig)
* "pulsation": Mit jedem Frame wird die Skalierung um ein "Wachstum" verändert (initial 0.1). Immer wenn die Skalierung >= 5 oder <= 0.2 ist, wird das Wachstum mit -1 multipliziert. (Victor, LibGDX)
* "multitexture": Zusätzlich zu den vorhandenen Texturen werden die Texturen wabbit_1 und wabbit_2 zum Texturenpool hinzugefügt (Victor, LibGDX)
* "alpha": Zusätzlich zu den vorhandenen Texturen wird die Textur wabbit_ghost hinzugefügt, die halb transparent ist
* "thin": Zusätzlich zu den vorhandenen Texturen wird die Textur wabbit_y hinzugefügt, die viel Voll-Transparenz enthält.
* "texturechange": Mit jedem Frame bekommt jeder Bunny eine neue zufällige Textur aus dem Texturenpool zugewiesen. (Max, XNA)
* "animation": n Bunnies werden in die linke obere Ecke gezeichnet und mit zufälliger Geschwindigkeit in X und Y Richtung initialisiert. Mit jedem Frame wird die Position jedes Bunnies mit seiner Geschwindigkeit neu berechnet. Die Y Geschwindigkeit wird zusätzlich durch "Schwerkraft" in jedem Frame beeinflusst. Wenn die Ränder des Frames erreicht werden, wird die Richtung umgekehrt. Dies führt zum Eindruck einer Hüpf-Animation für die Bunnies. (Max, XNA)
* "hdtexture": Die Textur wabbit_hd wird in den Texturenpool hinzugefügt und Bunnies mit dieser Textur werden auf die Höhe 37 herunterskaliert (Victor, LibGDX)
* "triangles": Anstelle von Bunnies werden Dreiecke zufälliger Farbe gezeichnet mit den Eckpunkten (0,37), (26,37), (13,0) (Patrick, SDL)
* "circles": Anstelle von Bunnies werden Kreise zufälliger Farbe gezeichnet mit dem Radius 13. (Patrick, SDL)
* "rectangles": Anstelle von Bunnies werden Rechtecke zufälliger Farbe gezeichnet mit den Punkten (0,0), (26,37) (Patrick, SDL)
* "lines": Anstelle von Bunnies werden Linien zufälliger Farbe gezeichnet mit den Punkten (0,0), (26,37) (Patrick, SDL)
* "particles": Anstelle von Bunnies werden Punkte zufälliger Farbe gezeichnet. (Patrick, SDL)
* "texts": Anstelle von Bunnies wird ein Text ("Hello World!") in zufälliger Farbe gerendert (Patrick, SDL)


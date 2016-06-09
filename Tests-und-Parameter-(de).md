Genereller Aufbau aller Tests:
* es gibt eine unabhängige Variable n, die spezifisch ist für einen Test (z.B. Anzahl von gezeichneten Objekten, Anzahl der gezeichneten Linien); beim Starten des Tests werden hierzu Minimal- und Maximalwerte sowie die Schrittweite übergeben
* es gibt außerdem eine abhängige Variable, das ist immer die Zeit, die ein Frame zum Rendern benötigt (in Sekunden)
* wir lassen die unabhängige Variable vom Minimal- bis zum Maximalwert laufen, erhöhen alle 100 Frames schrittweise, messen während der foldenden 10 Frames die Zeit, die zum Rendern benötigt wird, und loggen dann "UV-Zeit-Tupel", z.B. (2000, 0.11231)
* die Datenreihen der verschiedenen Frameworks werden jeweils pro Test in einem Diagramm miteinander verglichen

Hier werden alle Tests beschrieben. Es wird jeweils genau definiert, was in jedem Frame gezeichnet wird; n ist die unabhängige Variable:

Standard-Tests:
* "standard": n Bunnies werden in die linke obere Ecke gezeichnet. (Patrick, SDL)
* "random": n Bunnies werden in jedem Frame an eine neue zufällige Stelle gezeichnet. (Patrick, SDL)
* "scaled": n Bunnies werden an zufällige feste Position gezeichnet. Mit jedem Frame wird die Skalierung um ein "Wachstum" verändert (initial 0.1). Immer wenn die Skalierung >= 5 oder <= 0.2 ist, wird das Wachstum mit -1 multipliziert. (Victor, LibGDL)
* "multitexture": n Bunnies werden an zufällige feste Position gezeichnet. Jeder Bunny hat eine feste Textur, die zufällig aus drei Texturen ausgewählt wird. (Victor, LibGDL)
* "texturechange": n Bunnies werden an zufällige feste Position gezeichnet. Mit jedem Frame bekommt jeder Bunny eine zufällig aus drei Texturen ausgewählte neue Textur. (Max, XNA)
* "animation": n Bunnies werden in die linke obere Ecke gezeichnet und mit zufälliger Geschwindigkeit in X und Y Richtung initialisiert. Mit jedem Frame wird die Position jedes Bunnies mit seiner Geschwindigkeit neu berechnet. Die Y Geschwindigkeit wird zusätzlich durch "Schwerkraft" in jedem Frame beeinflusst. Wenn die Ränder des Frames erreicht werden, wird die Richtung umgekehrt. Dies führt zum Eindruck einer Hüpf-Animation für die Bunnies. (Max, XNA)


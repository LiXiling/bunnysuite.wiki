Genereller Aufbau aller Tests:
* es gibt eine unabhängige Variable n, die spezifisch ist für einen Test (z.B. Anzahl von gezeichneten Objekten, Anzahl der gezeichneten Linien); beim Starten des Tests werden hierzu Minimal- und Maximalwerte sowie die Schrittweite übergeben
* es gibt außerdem eine abhängige Variable, das ist immer die Framerate
* wir lassen die unabhängige Variable vom Minimal- bis zum Maximalwert laufen, erhöhen jede Sekunde schrittweise, messen während der foldenden Sekunde die Framerate und loggen dann "UV-Framerate-Tupel", z.B. (2000, 64.3445)
* die Datenreihen der verschiedenen Frameworks werden jeweils pro Test in einem Diagramm miteinander verglichen

Hier werden alle Tests beschrieben. Es wird jeweils genau definiert, was in jedem Frame gezeichnet wird; n ist die unabhängige Variable:

Standard-Tests:
* "standard": n Bunnies werden in die linke obere Ecke gezeichnet.
* "random": n Bunnies an eine zufällige Stelle gezeichnet.
* "rotated-rect": n Bunnies werden um 90°, 180° oder 270° gedreht an eine zufällige Stelle gezeichnet.
* "rotated-free": n Bunnies werden mit zufälliger Rotation an eine zufällige Stelle gezeichnet.
* "scaled": n Bunnies werden mit einem zufälligem Skalierungsfaktor zwischen 5.0 und 0.2 skaliert an eine zufällige Stelle gezeichnet.

Weitere geplante Tests:

Animationen:
* Anzahl animierter Bunnies
* Name der Grafik, die als animierter Bunny benutzt wird

Primitive:
* n Linien mit zufälliger Orientierung werden gezeichnet
* n Rechtecke mit einer Seitenlänge zwischen 5 und 500 Pixeln werden an zufällige Stellen gezeichnet
* n Kreise mit zufälligem Radius werden gezeichnet
* n Dreiecke werden gezeichnet

Text:
* Anzahl Text rendern
* welcher Text gerendert wird
* welcher Font zum Textrendern verwendet wird
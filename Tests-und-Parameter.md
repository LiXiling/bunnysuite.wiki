Genereller Aufbau aller Tests:
* es gibt eine unabhängige Variable, die spezifisch ist für einen Test (z.B. Anzahl von gezeichneten Objekten, Anzahl der gezeichneten Linien); wir definieren dafür Minimal- und Maximalwerte sowie die Schrittweite
* es gibt außerdem eine abhängige Variable, das ist immer die Framerate
* wir lassen die unabhängige Variable vom Minimal- bis zum Maximalwert laufen, erhöhen jede Sekunde schrittweise, messen während der foldenden Sekunde die Framerate und loggen dann den Mittelwert als "UV-Framerate-Tupel", z.B. (2000, 64.3445)
* die anderen Parameter werden nur am Anfang festgelegt und bleiben während des Tests konstant
* daraus kann man später schicke Vergleichsdiagramme bauen, also die Graphen der einzelnen Frameworks in ein Diagramm legen

Folgende Parameter für die Tests gibt es:

Standard-Tests:
* Anzahl Bunnies normal
* Anzahl Bunnies gedreht
* Anzahl Bunnies skaliert
* Name der Grafik, die als Bunny benutzt wird

Animationen:
* Anzahl animierter Bunnies
* Name der Grafik, die als animierter Bunny benutzt wird

Primitive:
* Anzahl Linien
* Anzahl Rechtecke
* Anzahl Kreise
* Anzahl Dreiecke
* (kann man vielleicht auch zusammenfassen...)

Text:
* Anzahl Text rendern
* welcher Text gerendert wird
* welcher Font zum Textrendern verwendet wird

Beim Aufruf eines Tests werden Werte für all diese Parameter angegeben. Außerdem wird ein Parameter als unabhängige Variable festgelegt mit min, max und step.
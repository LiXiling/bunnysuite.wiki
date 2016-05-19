Konzept für Architektur: 

* Es gibt eine ausführbare Datei (App.exe) für jedes Framework. Diese Datei wird von einem Manager-Skript gestartet und bekommt die Parameter als JSON-String über die Command-Line übergeben. 
* Das Manager-Skript ist dafür zuständig, alle Tests nacheinander zu starten und anschließend die Logs zu analysieren und die Ergebnisse in ein übersichtliches Format zu bringen.
* Das Manager-Skript selbst muss auch irgendwoher wissen, welche Tests wir jetzt haben wollen. Das wird erstmal als hardcodierte Variable definiert, später können wir auch ne GUI oder Command-Line draus machen.

Der Ablauf von einem Test ist so:

1. Zuerst werden die Parameter eingelesen (JSON über Command-Line). 
2. Das Logfile wird gestartet und wir schreiben die Settings hinein.
3. Dann wird der Test ablaufen lassen. Einmal pro Sekunde wird der Wert der unabhängigen Variable und die Framerate geloggt.
4. Wann der Test beendet ist, hängt von den Settings ab. Auf jeden Fall beendet sich die EXE dann.
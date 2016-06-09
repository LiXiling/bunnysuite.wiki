Konzept für Architektur: 

* Es gibt eine ausführbare Datei (App.exe) für jedes Framework. Diese Datei wird von einem Manager-Skript gestartet und bekommt die Parameter über die Command-Line übergeben. 
* Das Manager-Skript ist dafür zuständig, alle Tests nacheinander zu starten und anschließend die Logs zu analysieren und die Ergebnisse in einem Diagramm zu visualisieren.
* Das Manager-Skript selbst muss auch irgendwoher wissen, welche Tests wir durchführen wollen. Das wird erstmal als hardcodierte Variable definiert, später können wir auch ne GUI draus machen.

Der Ablauf eines Tests:

1. Zuerst werden die Parameter eingelesen (über Command-Line). 
2. Das Logfile wird gestartet und wir schreiben die Settings hinein.
3. Dann wird der Test ablaufen gelassen. Einmal pro 10 Drawcalls wird der Wert der unabhängigen Variable und die durchschnittliche Renderzeit der 10 Frames (in s) geloggt.
4. Wann der Test beendet ist, hängt von den Settings ab. Auf jeden Fall beendet sich die EXE dann.
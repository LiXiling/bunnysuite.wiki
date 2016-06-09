Concept:

For every Framework there is an executable (App.exe). A management script executes these and gives the test parameters per commandline arguments.
This script starts the tests in all framework consecutively and automatically. It then analyzes the created log files and visualizes them in a chart.
At the moment, the different available tests are saved as harcoded variables in the script. Future expansions could include a GUI to aid in this task.

Test Procedure:

* Test parameters are read as command line arguments.
* A Logfile is created and the test settings are written to the log.
* The test is then started. Once per 10 drawcalls the independent parameter (e.g. # of bunnies) is saved together with the average render time for these frames (delta time) in seconds.
* The end of the Test is defined in the Test settings. When the end is reached, the program exits normally.
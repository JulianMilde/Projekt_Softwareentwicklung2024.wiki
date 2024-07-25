# Installationsdokumentation
Hier befinden sich Informationen zu den benötigten Paketen und Softwarevoraussetzungen.
                                                      
Benötigte Software:     
- mindestens Windows 6.1                                                                                                                          
- IDE: Visual Studio, Visual Studio Code oder ähnliche
- .net8.0
- Github zum Hosten des Repositorys und Zusammenarbeit sowie Github Actions für Tests und Dokumentation
- Statiq für Dokumentation
- NuGet für Paketverwaltung
- xUnit als Test-Framework
- verschiedene Pakete 

Benötigte Pakete (über NuGet Paketmanager):                                                                                                              
Für IsolinesProj:
- OxyPlot.Core, Version 2.1.0 (Version 2.1.2 funktioniert auch, wurde aber weniger getestet)
- OxyPlot.WindowsForms, Version 2.1.0
- Statiq.Web.GitHub, Version 1.0.0-beta.60   
                                                                                                         
Für TestIsolineProj:                                                                                                                                    
- coverlet.collector, Version 3.1.0
- Microsoft.NET.Test.Sdk, Version 17.8.0
- xunit, Version 2.4.1
- xunit.runner.visualstudio, Version 2.4.3
- OxyPlot.Core, Version 2.1.0
- OxyPlot.WindowsForms, Version 2.1.0      
                                                                                                           
Für VerticalGradient:
- OxyPlot.Core, Version 2.1.2
- OxyPlot.SkiaSharp, Version 2.1.2    
                                                                                                               
Für TestVerticalGradient:
- coverlet.collector, Version 6.0.2
- xunit, Version 2.4.1
- xunit.runner.visualstudio, Version 2.4.3
- Microsoft.NET.Test.Sdk, Version 17.10.0
- OxyPlot.Core, Version 2.1.2
- OxyPlot.SkiaSharp, Version 2.1.2


# Benutzerdokumentation
Die Methodendokumentation wurde im Code durchgeführt (mithilfe von Dokumentationskommentaren ///). Dort werden mit "summary" der Inhalt und die Funktionsweise von Klassen und Methoden kurz erklärt, sowie bei Bedarf mit "param" enthaltene Parameter/Variablen aufgeführt und mit "returns" Rückgabewerte angegeben. Zusätzlich befindet sich in der ReadMe file ein Link zu den mit Doxygen erstellten Dokumentationen. Um diese durchzuführen wurden zahlreiche Kommentare benötigt, die die Übersichtlichkeit vom Code einschränken. Deshalb sind in den auf GitHub befindlichen Programmen kürzere Kommentare enthalten. Weitere Informationen über die Benutzerschnittstellen erhalten Sie außerdem in dem Tutorial (siehe ReadMe file).

# Datendokumentation
Ein Klassendiagramm wurde bereits für den Softwareentwurf erstellt, von diesen sind wir jedoch teils abgewichen. Auch hier lassen sich Informationen zur Datendokumentation bei der durch Doxygen erstellten Dokumentation finden.                                                                               
Im Teilprogramm des Vertikalgradienten werden die Daten für die x-Koordinate sowie für die gemessenen magnetischen Feldstärkewerte in Höhe 1 und 2 aus der selbst erstellten CSV-Datei Vertikalgradient.csv eingelesen und in double Listen überführt. Die Daten für Höhe 1 und Höhe 2 werden über die Kommandozeile vom Benutzer eingegeben und in den Variablen double h1 und double h2 gespeichert. Dabei ist die Benutzereingabe so konfiguriert, dass nur positive Eingaben für die Höhe angenommen werden, da negative Eingaben im physikalischen Kontext keinen Sinn ergeben würden. Die Daten werden verarbeitet, die Ausgabe erfolgt in Form eines Diagrammes des Vertikalgradienten Vertikalgradient.svg sowie der Ausgabe der Tiefe und des Auswertungstextes über die Konsole.                                                                                                                                           
Im Teilprogramm der Isolinienkarte werden die Daten für die x- und y-Koordinate sowie für die gemessene magnetische Feldstärke aus der ebenso selbst erstellten CSV-Datei test.csv eingelesen und in double Listen abgespeichert und interpoliert. Die Daten werden verarbeitet und in Form einer Isolinienkarte wieder ausgegeben.                                                                                                                
Die Datenverarbeitung wurde erfolgreich implementiert und lokal getestet.

# Entwicklungsdokumentation
Beteiligte Personen: Tom Arzig und Julian Milde
                                                                                                       
**Entwicklungsschritt 1: Finden des Themas der Projektarbeit und Zielsetzung**                                                                                       
Zur Diskussion standen die Entwicklung eines Spiels und die Auswertung der Magnetischen Kartierung im Rahmen des Grundlagenpraktikums des Moduls Einführung in die Geophysik. Die Entscheidung fiel auf die Auswertung der Magnetischen Kartierung. Es sollte eine Isolinienkarte des Messgebiets sowie ein Diagramm des Vertikalgradienten erstellt werden. Außerdem sollte die Tiefe der gefundenen Anomalie berechnet und ein kurzer Auswertungstext ausgegeben werden. Wir haben unseren Schwerpunkt dabei auf die Isolinienkarte gelegt, da wir dies für das interessantere Programm hielten und dieses auch anschaulicher ist.

**Entwicklungsschritt 2: Aufteilung der Arbeit, mögliche Umsetzungsvarianten und Einstieg ins Projekt**                                                                                             
Um die Arbeit möglichst gleichmäßig aufzuteilen, wurde folgende Teilung festgelegt: Julian --> Programmieren der Isolinienkarte; Tom --> Programmieren des Diagramms des Vertikalgradienten, der Tiefenberechnung und des Auswertungstextes.
Danach folgte das Einlesen in das Thema, sowie in die Möglichkeiten der Umsetzung eines solchen Projekts. Es wurde nach C#-Paketen gesucht, mit denen Diagramme und vor allem Isolinienkarten erstellt werden konnten. Es standen z. Bsp. Scottplot oder auch ThinkGeo zur Diskussion. Letzten Endes fiel die Wahl jedoch auf verschiedene Oxyplot-Pakete. Auf Github wurde ein Repository zum Projekt angelegt, wo bereits die Zielstellung des Projekts bzw. die spezifische Fragestellung festgelegt wurden.

**Entwicklungsschritt 3: Softwareentwurf und Programmierung der Codes**                                                                                                                                                                       
Auf Github wurden Issues für den Softwareentwurf, die Isolinienkarte und den Vertikalgradienten, sowie für Tests und die Dokumentation erstellt. Der Softwareentwurf wurde in Form von Use-Case-, Aktivitäts- und Klassendiagrammen im Wiki eingestellt. Danach wurde mit der Programmierung der zwei Teilprogramme begonnen, die später zusammengefügt werden sollten. Die Codes für die beiden Programme wurden vom jeweils zuständigen Partner entwickelt. Julian hat mit der Interpolation für die Heatmap begonnen, welche mit Hilfe eines Kommilitonen erstellt wurde. Danach wurden die eigentliche Heatmap und die Isolinien umgesetzt. Wenig später folgten feine Änderungen, welche laut dem eigentlichen Plan deutlich später erfolgen sollten, aber wegen Zeitproblemen (Matheklausur) vorgezogen wurden.
Tom hingegen hat sich mit der Erstellung des Diagramms des Vertikalgradienten, sowie mit der Umsetzung der Tiefenberechnung und der Auswertung der erhaltenen Ergebnisse beschäftigt.

**Entwicklungsschritt 4: Erstellung von Tests und Dokumentation, Arbeit am Github Repository**                                                                                    
Zuletzt erarbeitete jeder zu seinem jeweiligen Teilprogramm automatische Tests und Dokumentation. Die Tests wurden erst lokal ausprobiert, wo nach einigen Problemen alles reibungslos funktionierte. Als versucht wurde die Programme und Tests auf Github hochzuladen, gab es allerdings einige Probleme, z.Bsp. mit den Workflows. Diese wurden jedoch behoben. Des Weiteren sollte die Dokumentation ursprünglich über Statiq.Web implementiert werden. Da es dort jedoch zu zahlreichen Problemen kam wurde kurzfristig zu Doxygen gewechselt (automatische Dokumentation siehe ReadMe file). Der Code des jeweils anderen wurde kurz gegengelesen und manuell überprüft. Weiterhin wurde im Wiki die Dokumentation des Projekts vorangetrieben.

**Entwicklungsschritt 5: Vollendung des Projekts**                                                                                                      
Die Teilprogramme wurden in den Main Branch gemerged und es wurde zusätzlich ein Tutorial-Video zur Erklärung des Projekts angefertigt und hochgeladen.
Die einzelnen Versionen/Änderungen können durch die Commits, Issues und Kommentare nachvollzogen werden.

# Testdokumentation

## Allgemeine Einstellungen zu Tests
Es wurde festgelegt, dass Commits nur dann erfolgreich sind, wenn sie die integrierten Tests bestanden haben. Ansonsten schlägt der Commit fehl.
Tests wurden sowohl lokal, als auch über den Workflow durchgeführt. Die Dateien wurden nur dann auf GitHub gepusht, wenn diese Tests auch erfolgreich waren.


## Testdokumentation für das Isolinien-Programm
Der erste Test, **_ReadCsvAsync_ValidFile_ReturnsPointsList_**, prüft, ob die CSV-Datei korrekt gelesen wird und eine Liste von Punkten zurückgibt. Er dient dazu, um festzustellen ob das Einlesen der CSV-Datei wirklich funktioniert.

Der nächste Test **_ReadCsvAsync_EmptyFile_ReturnsEmptyList_** dient dem Fall einer leeren Datei. Er soll dafür sorgen, dass kein Fehler entsteht, wenn die Datei leer ist, sondern eine leere Liste ausgegeben wird.

Für einen ähnlichen Fall ist **_ReadCsvAsync_HeaderOnlyFile_ReturnsEmptyList_** da. Wenn nur eine Kopfzeile in der Datei existiert, soll eine leere Liste zurückgegeben werden.

**_ReadCsvAsync_SingleLineFile_ReturnsSinglePoint_** hingegen testet, ob die CSV-Datei mit nur einer Datensatzzeile korrekt verarbeitet wird und einen einzelnen Punkt zurückgibt.

Der Test **_ScalarField_Interpolate_MinResolution_ReturnsValidArray_** wiederum prüft die Interpolationsfunktion bei minimaler Auflösung. Denn dann soll ein 1x1-Array zurückgegeben werden.

Der Test **_ScalarField_Interpolate_SmallNumberOfPoints_ReturnsValidArray_** testet die Interpolation mit einer kleinen Anzahl an Punkten. Hierbei wird die Spalten und Zeilenzahl überprüft.

Schließlich überprüft der Test **_ScalarField_Constructor_NullPoints_ThrowsArgumentNullException_**, ob der Konstruktor der ScalarField-Klasse eine ArgumentNullException auswirft, wenn null übergeben wird. 

## Testdokumentation für das Vertikalgradientenprogramm
Der Test **_CSVReader_ShouldReadCSVCorrectly_** überprüft, ob der "CSV-Reader" die CSV-Datei korrekt einliest und die Werte in die entsprechenden Listen überträgt.

Der nächste Test **_GradientCalculator_ShouldCalculateGradientsCorrectly_** prüft, ob die Gradienten von "GradientCalculator" richtig berechnet werden. Dafür werden die berechneten Gradienten mit den erwarteten Gradienten verglichen.

**_GradientCalculator_ShouldFindMaxGradientIndex_** testet, ob "GradientCalculator" den Index des höchsten Gradienten findet. Auch hier wird ein erwarteter Wert zum Vergleich herangezogen.

Der Test **_GradientCalculator_ShouldCalculateDepthCorrectly_** prüft, ob die Methode "CalculateDepth" die Tiefe der Anomalie korrekt berechnet. Wie bei den zwei vorherigen Tests wird auch hier ein Wert für die Tiefe anhand gegebener Ausgangsgrößen berechnet und mit dem erwarteten Wert verglichen.

**_PlotGenerator_ShouldCreatePlotFile_** überprüft, ob die Methode "CreatePlot" die Plotdatei korrekt erstellt. Dafür wird geprüft, ob die Datei "Vertikalgradient.svg" nach der Erstellung der Plotdatei existiert.

Zuletzt wird "AnomalyAnalyzer" mit dem Test **_AnomalyAnalyzer_ShouldAnalyzeAnomalyCorrectly_** getestet. Der Test stellt sicher, dass die Ausgabe den erwarteten Text enthält und die Datei mit dem Diagramm des Vertikalgradienten "Vertikalgradient.svg" erstellt wird.

# Erklärung des Workflows

Hier werden die einzelnen Bestandteile des verwendeten Workflows erklärt.

"name" definiert den Namen des Workflows.              
                                                                                                
Der Abschnitt, der mit "on" beginnt, spezifiziert, wann der Workflow ausgeführt wird. Nämlich wenn ein push in einen spezifischen Branch bzw. ein pull-request in dem main Branch durchgeführt wird.
Im nächsten Abschnitt, der mit "job" beginnt, wird definiert, dass der Buildvorgang (job: build) auf dem neuesten Windows-Build-Agent ausgeführt wird.
Danach kommt ein Abschnitt, der verschiedene Schritte definiert. Zuerst wird das Repository geklont, damit ein Zugriff auf den Code ermöglicht wird. Daraufhin .NET-Version 8.0.x installiert, um die benötigte Entwicklungsumgebung herzustellen.
Des Weiteren werden alle NuGet-Abhängigkeiten und Pakete wiederhergestellt. Bevor die Tests erfolgen können wird das Haupt- und das Testprogramm gebaut. Danach werden dann die entsprechenden Tests durchgeführt (siehe Testprojekt). Als letztes wird dann nochmal die Umgebungskonfiguration kontrolliert.
Wie bereits bei der Testdokumentation erklärt, haben wir uns dazu entschieden die Test zu erst lokal und dann über Github Actions auszuführen. Eine Absprache, welche Tests durchgeführt werden sollen erfolgt nicht direkt stattdessen wurden die jeweiligen Tests bei Github angeschaut.
Wir haben uns letztendlich gegen eine automatische Dokumentation via Workflow (statiq) entschieden, deshalb ist dies nicht (mehr) im Workflow enthalten. Stattdessen haben wir Doxygen zur Generierung einer automatischen Dokumentation genutzt.

# API
## Isolinienkarte

**Klasse:**  
`ScalarFieldPoint`  
Repräsentiert einen Punkt in einem Skalarfeld.

**Attribute:**
- `double X`  
  Gibt die X-Koordinate des Punktes zurück.

- `double Y`  
  Gibt die Y-Koordinate des Punktes zurück.

- `double Scalar`  
  Gibt den Skalarwert an der Stelle zurück.

**Konstruktor:**
- `ScalarFieldPoint(double x, double y, double scalar)`  
  Initialisiert eine neue Instanz der Klasse `ScalarFieldPoint`.


**Klasse:**  
`ScalarField`  
Repräsentiert das gesamte Skalarfeld und bietet Interpolationsmethoden.

**Attribute:**
- `double MinX`  
  Gibt den minimalen X-Wert im Skalarfeld zurück.

- `double MaxX`  
  Gibt den maximalen X-Wert im Skalarfeld zurück.

- `double MinY`  
  Gibt den minimalen Y-Wert im Skalarfeld zurück.

- `double MaxY`  
  Gibt den maximalen Y-Wert im Skalarfeld zurück.

- `int ResolutionX`  
  Die Auflösung in der X-Richtung.

- `int ResolutionY`  
  Die Auflösung in der Y-Richtung.

**Konstruktor:**
- `ScalarField(List<ScalarFieldPoint> points, int resolutionX, int resolutionY)`  
  Initialisiert eine neue Instanz der Klasse `ScalarField`.

**Methoden:**
- `public double[,] Interpolate()`  
  Führt eine bilineare Interpolation durch, um ein 2D-Array der interpolierten Werte zu erzeugen.

- `private double BilinearInterpolate(double x, double y)`  
  Führt eine bilineare Interpolation an den angegebenen Koordinaten durch.


**Klasse:**  
`CsvReader`  
Bietet Methoden zum asynchronen Lesen von Skalarfeldpunkten aus einer CSV-Datei.

**Methoden:**
- `public static async Task<List<ScalarFieldPoint>> ReadCsvAsync(string filePath)`  
  Liest Skalarfeldpunkte asynchron aus der angegebenen CSV-Datei.

**Klasse:**  
`Program`  
Hauptprogramm zum Demonstrieren der Skalarfeldinterpolation und des Plottens.

**Methoden:**
- `static async Task Main(string[] args)`  
  Einstiegspunkt des Programms.

- `static double[] ArrayFromRange(double min, double max, int count)`  
  Generiert ein Array von Werten zwischen `min` und `max` in der angegebenen Auflösung.

- `static double[] GenerateContourLevels(double min, double max, int levels)`  
  Generiert eine Liste von Isolinien-Ebenen zwischen `min` und `max`.

- `static void SavePlotAsImage(PlotModel model, string filePath)`  
  Speichert den Plot als PNG-Datei.


## Vertikalgradient

**Klasse:**
AnomalyAnalyzer  
Analysiert Anomalien, indem ein Vertikalgradient-Diagramm erstellt und eine Tiefenberechnung durchgeführt wird.

**Unterklasse:**
CSVReader  
Stellt Methoden zum Lesen von Werten aus einer CSV-Datei zur Verfügung.

**Attribute:**
- `List<double> XValues`  
  Gibt die X-Koordinaten der Punkte zurück.

- `List<double> BH1Values`  
  Gibt die Werte der magnetischen Feldstärke in Höhe 1 zurück.

- `List<double> BH2Values`  
  Gibt die Werte der magnetischen Feldstärke in Höhe 2 zurück.

**Konstruktor:**
- `CSVReader(string filePath)`  
  Initialisiert eine neue Instanz der Klasse CSVReader und liest Werte aus der angegebenen CSV-Datei ein.

**Methoden:**
- `private void ReadCSV(string filePath)`  
  Liest Werte aus der CSV-Datei und speichert sie in den Attributen `XValues`, `BH1Values` und `BH2Values`.

**Unterklasse:**
GradientCalculator  
Berechnet die Gradienten und die Tiefe der Anomalie.

**Attribute:**
- `List<double> Gradients`  
  Gibt die berechneten Gradienten zurück.

- `int MaxGradientIndex`  
  Gibt den Index des maximalen Gradienten zurück.

**Konstruktor:**
- `GradientCalculator(List<double> bH1Values, List<double> bH2Values, double h1, double h2)`  
  Initialisiert eine neue Instanz der Klasse GradientCalculator, berechnet die Gradienten und sucht den Index des maximalen Gradienten.

**Methoden:**
- `private void CalculateGradients(List<double> bH1Values, List<double> bH2Values, double h1, double h2)`  
  Berechnet die Gradienten basierend auf den Messwerten und den Höhen `h1` und `h2`.

- `private void FindMaxGradientIndex()`  
  Bestimmt den Index des maximalen Gradienten.

- `public double CalculateDepth(double h1, double h2, double bH1, double bH2)`  
  Berechnet die Tiefe der Anomalie anhand der Höhen und der magnetischen Feldstärke.

**Unterklasse:**
PlotGenerator  
Verantwortlich für das Erstellen des Vertikalgradient-Diagramms.

**Attribute:**
- `List<double> xValues`  
  Gibt die X-Koordinaten der Punkte zurück.

- `List<double> gradients`  
  Gibt die berechneten Gradienten zurück.

**Konstruktor:**
- `PlotGenerator(List<double> xValues, List<double> gradients)`  
  Initialisiert eine neue Instanz der Klasse PlotGenerator mit den angegebenen Werten für `xValues` und `gradients`.

**Methoden:**
- `public void CreatePlot()`  
  Erstellt ein Diagramm des Vertikalgradienten und speichert es als SVG-Datei.

**Methode:**
- `public void AnalyzeAnomaly(string filePath, double h1, double h2)`  
  Führt die Analyse der Anomalie durch, indem Instanzen von `CSVReader`, `GradientCalculator` und `PlotGenerator` erstellt werden. Berechnet die Tiefe, erstellt das Diagramm und gibt einen Auswertungstext aus.


**Klasse:**
Program  
Hauptprogramm zum Einlesen der Höhenwerte und zum Aufrufen von `AnomalyAnalyzer`.

**Methoden:**
- `static void Main(string[] args)`  
  Einstiegspunkt des Programms. Liest die Höhenwerte von der Konsole ein und ruft die Methode `AnalyzeAnomaly` auf.

- `static double ReadDouble(string prompt)`  
  Liest eine Gleitkommazahl von der Konsole ein, behandelt falsche Eingaben und gibt den Wert zurück.


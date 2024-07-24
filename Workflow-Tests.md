# **Dokumentationen**

## Installationsdokumentation
Die Informationen zu benötigten Paketen, der erforderlichen Software und den benutzten Versionen befindet sich in der Readme-Datei.

## Benutzerdokumentation
Die Methodendokumentation wurde im Code durchgeführt (mithilfe von Dokumentationskommentaren ///). Dort werden mit "summary" der Inhalt und die Funktionsweise von Klassen und Methoden kurz erklärt, sowie bei Bedarf mit "param" enthaltene Parameter/Variablen aufgeführt und mit "returns" Rückgabewerte angegeben.

## Datendokumentation

## Entwicklungsdokumentation
Beteiligte Personen: Tom Arzig und Julian Milde                                                                                                       
**Entwicklungsschritt 1: Finden des Themas der Projektarbeit**
Zur Diskussion standen die Entwicklung eines Spiels und die Auswertung der Magnetischen Kartierung im Rahmen des Grundlagenpraktikums des Moduls Einführung in die Geophysik. Die Entscheidung fiel auf die Auswertung der Magnetischen Kartierung.

**Entwicklungsschritt 2: Mögliche Umsetzungsvarianten**
Einlesen in das Thema sowie in die Möglichkeiten der Umsetzung eines solchen Projekts. Es wurde nach C#-Paketen gesucht, mit denen Diagramme und vor allem Isolinienkarten erstellt werden konnten.

## Testdokumentation

### Allgemeine Einstellungen zu Tests
Es wurde festgelegt, dass Commits nur dann erfolgreich sind, wenn sie die integrierten Tests bestanden haben. Ansonsten schlägt der Commit fehl.
Tests wurden sowohl lokal, als auch über den Workflow durchgeführt. Die Dateien wurden nur dann auf GitHub gepusht, wenn diese Tests auch erfolgreich waren.


### Testdokumentation für das Isolinien-Programm
Der erste Test, **_ReadCsvAsync_ValidFile_ReturnsPointsList_**, prüft, ob die CSV-Datei korrekt gelesen wird und eine Liste von Punkten zurückgibt. Er dient dazu, um festzustellen ob das Einlesen der CSV-Datei wirklich funktioniert.

Der nächste Test **_ReadCsvAsync_EmptyFile_ReturnsEmptyList_** dient dem Fall einer leeren Datei. Er soll dafür sorgen, dass kein Fehler entsteht, wenn die Datei leer ist, sondern eine leere Liste ausgegeben wird.

Für einen ähnlichen Fall ist **_ReadCsvAsync_HeaderOnlyFile_ReturnsEmptyList_** da. Wenn nur eine Kopfzeile in der Datei existiert, soll eine leere Liste zurückgegeben werden.

**_ReadCsvAsync_SingleLineFile_ReturnsSinglePoint_** hingegen testet, ob die CSV-Datei mit nur einer Datensatzzeile korrekt verarbeitet wird und einen einzelnen Punkt zurückgibt.

Der Test **_ScalarField_Interpolate_MinResolution_ReturnsValidArray_** wiederum prüft die Interpolationsfunktion bei minimaler Auflösung. Denn dann soll ein 1x1-Array zurückgegeben werden.

Der Test **_ScalarField_Interpolate_SmallNumberOfPoints_ReturnsValidArray_** testet die Interpolation mit einer kleinen Anzahl an Punkten. Hierbei wird die Spalten und Zeilenzahl überprüft.

Schließlich überprüft der Test **_ScalarField_Constructor_NullPoints_ThrowsArgumentNullException_**, ob der Konstruktor der ScalarField-Klasse eine ArgumentNullException auswirft, wenn null übergeben wird. 

### Testdokumentation für das Vertikalgradientenprogramm
Der Test **_CSVReader_ShouldReadCSVCorrectly_** überprüft, ob der "CSV-Reader" die CSV-Datei korrekt einliest und die Werte in die entsprechenden Listen überträgt.

Der nächste Test **_GradientCalculator_ShouldCalculateGradientsCorrectly_** prüft, ob die Gradienten von "GradientCalculator" richtig berechnet werden. Dafür werden die berechneten Gradienten mit den erwarteten Gradienten verglichen.

**_GradientCalculator_ShouldFindMaxGradientIndex_** testet, ob "GradientCalculator" den Index des höchsten Gradienten findet. Auch hier wird ein erwarteter Wert zum Vergleich herangezogen.

Der Test **_GradientCalculator_ShouldCalculateDepthCorrectly_** prüft, ob die Methode "CalculateDepth" die Tiefe der Anomalie korrekt berechnet. Wie bei den zwei vorherigen Tests wird auch hier ein Wert für die Tiefe anhand gegebener Ausgangsgrößen berechnet und mit dem erwarteten Wert verglichen.

**_PlotGenerator_ShouldCreatePlotFile_** überprüft, ob die Methode "CreatePlot" die Plotdatei korrekt erstellt. Dafür wird geprüft, ob die Datei "Vertikalgradient.svg" nach der Erstellung der Plotdatei existiert.

Zuletzt wird "AnomalyAnalyzer" mit dem Test **_AnomalyAnalyzer_ShouldAnalyzeAnomalyCorrectly_** getestet. Der Test stellt sicher, dass die Ausgabe den erwarteten Text enthält und die Datei mit dem Diagramm des Vertikalgradienten "Vertikalgradient.svg" erstellt wird.






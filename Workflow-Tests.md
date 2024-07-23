# **Dokumentationen**

## Installationsdokumentation
Die Informationen zu benötigten Paketen, der erforderlichen Software und den benutzten Versionen befindet sich in der Readme-Datei.

## Benutzerdokumentation

## Datendokumentation

## Entwicklungsdokumentation

## Testdokumentation

### Allgemeine Einstellungen zu Tests
Es wurde festgelegt, dass Commits nur dann erfolgreich sind, wenn sie die integrierten Tests bestanden haben. Ansonsten schlägt der Commit fehl.
Tests wurden sowohl lokal, als auch über den Workflow durchgeführt. Die Dateien wurden nur dann auf GitHub gepusht, wenn diese Test auch erfolgreich waren.


### Testdokumentation für das Isolinien-Programm
Der erste Test, **_ReadCsvAsync_ValidFile_ReturnsPointsList_**, prüft, ob die CSV-Datei korrekt gelesen wird und eine Liste von Punkten zurückgibt. Er dient dazu, um festzustellen ob das Einlesen der CSV-Datei wirklich funktioniert.

Der nächste Test **_ReadCsvAsync_EmptyFile_ReturnsEmptyList_** dient dem Fall einer leeren Datei. Er soll dafür sorgen, dass kein Fehler entsteht, wenn die Datei leer ist, sondern eine leere Liste ausgegeben wird.

Für einen ähnlichen Fall ist **_ReadCsvAsync_HeaderOnlyFile_ReturnsEmptyList_** da. Wenn nur eine Kopfzeile in der Datei existiert, soll eine leere Liste zurückgegeben werden.

**_ReadCsvAsync_SingleLineFile_ReturnsSinglePoint_** hingegen testet, ob die CSV-Datei mit nur einer Datensatzzeile korrekt verarbeitet wird und einen einzelnen Punkt zurückgibt.

Der Test **_ScalarField_Interpolate_MinResolution_ReturnsValidArray_** wiederum prüft die Interpolationsfunktion bei minimaler Auflösung. Denn dann soll ein 1x1-Array zurückgegeben werden.

Der Test **_ScalarField_Interpolate_SmallNumberOfPoints_ReturnsValidArray_** testet die Interpolation mit einer kleinen Anzahl an Punkten. Hierbei wird die Spalten und Zeilenzahl überprüft.

Schließlich überprüft der Test **_ScalarField_Constructor_NullPoints_ThrowsArgumentNullException_**, ob der Konstruktor der ScalarField-Klasse eine ArgumentNullException auswirft, wenn null übergeben wird. 







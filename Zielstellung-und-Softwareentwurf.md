# Isolinienkarte




```## Aktivitätsdiagramm

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#ffcc00', 'primaryBorderColor': '#ffcc00', 'primaryTextColor': '#000000'}}}%%
graph TD
    A[Start] --> B[Read CSV File]
    B --> C[Create basic ScalarField]
    C --> D[Interpolate Field]
    D --> E[Generate Colormap]
    E --> F[Save Colormap to File]
    F --> G[End]
```

## Klassendiagramm

```mermaid
classDiagram
    class ScalarFieldPoint {
        +double X
        +double Y
        +double Scalar
        +ScalarFieldPoint(double x, double y, double scalar)
    }

    class ScalarField {
        -List~ScalarFieldPoint~ points
        -double minX
        -double maxX
        -double minY
        -double maxY
        -int resolutionX
        -int resolutionY
        +ScalarField(List~ScalarFieldPoint~ points, int resolutionX, int resolutionY)
        +double[,] Interpolate()
        -double BilinearInterpolate(double x, double y)
    }

    class Program {
        void Main(string[] args)
        List~ScalarFieldPoint~ ReadCSV(string filePath)
    }

     ScalarField "1" o-- "m" ScalarFieldPoint
    Program --> ScalarField
    Program --> ScalarFieldPoint



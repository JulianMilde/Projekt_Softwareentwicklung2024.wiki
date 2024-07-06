# Isolinienkarte


## Aktivitätsdiagramm

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#ffcc00', 'primaryBorderColor': '#ffcc00', 'primaryTextColor': '#000000'}}}%%
graph TD
    A[Start] --> B[Read CSV File]
    B --> C[Create basic ScalarField]
    C --> D[Interpolate Field]
    D --> E[Generate Colormap]
    E --> F[Save Colormap to File]
    F --> G[End]




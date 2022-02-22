# FundUS aus dem Source Code builden

1. Den Ordner "assimp_include" an einen Speicherplatz außerhalb des Projekt-Repositories verschieben.

2. Die Datei "visualization\DigsiteVisualization\Source\DigsiteVisualization\DigsiteVisualization.Build.cs" öffnen und die Speicherpfade für den assimp_include-Ordner (Zeile 19 und 20) an den in Schritt 1 festgelegten Speicherplatz anpassen.

3. Im Ordner "visualization\DigsiteVisualization" Rechtsklick auf die Datei DigsiteVisualization.uproject und "Generate Visual Studio project files" auswählen.

4. Das Visual Studio-Projekt über die Datei DigsiteVisualization.sln öffnen und den C++-Code builden.

5. Erst nach erfolgreichem Build des C++-Codes das Unreal-Projekt öffnen.

6. Unreal-Projekt auf "Shipping"-Konfiguration für 64bit Windows bauen.

# [EN] Build FundUS from source

1. Move the folder "assimp_include" to a location on your disk outside of the project archive.

2. Open up the file "visualization\DigsiteVisualization\Source\DigsiteVisualization\DigsiteVisualization.Build.cs". Replace the paths to the assimp_include folder in lines 19 and 20 with your local paths.

3. In the folder "visualization\DigsiteVisualization", right click on the DigsiteVisualization.uproject file and select "Generate Visual Studio project files".

4. Open the Visual Studio project via DigsiteVisualization.sln and build the C++ code.

5. Only after building the C++ code successfully, open up the Unreal project.

6. Build Unreal project in "Shipping" configuration for 64bit Windows.
_For English version, see below._

_Diese Anleitung richtet sich primär an reine Nutzer der Software, weshalb die Beschreibungen ausführlich und ohne Voraussetzung allzu umfangreicher technischer Kenntnisse gehalten sind._

# Voraussetzungen

Auf dem System muss eine **Java-Installation** vorhanden sein, die mit JAR-Dateien assoziiert ist. Wenn unsicher ist, ob eine Java-Installation vorhanden ist, sollte in jedem Fall der Start über Konsole durchgeführt werden (siehe unten). Wenn keine Java-Installation vorhanden ist, wird dort ein Fehler angezeigt. In diesem Fall muss Java installiert werden (siehe https://java.com/de/).

Auch benötigt die Visualisierung eine **DirectX Runtime**. Ist diese nicht vorhanden, wird sie beim ersten Start der Visualisierung installiert.

**Port 2020** muss frei sein. Falls dies unsicher ist, sollte in jedem Fall der Start über Konsole durchgeführt werden (siehe unten). Ist der Port belegt, wird eine Fehlermeldung angezeigt.

# Fehlerberichte

Falls die Anwendung unerwartet abstürzt oder anderweitige Fehler auftreten, kann unter _logs/digsite-visualization-log.log_ der Log des Servers überprüft werden, um eventuelle Fehlermeldungen zu analysieren.

Falls bei Ihnen ein Fehler auftritt, den Sie nicht zuordnen können, können Sie dem Projekt weiterhelfen, indem Sie ein [Issue](https://github.com/SelinaAndrews/FundUS/issues) anlegen und ihre Log-Datei anhängen.

# Programmstart

Für den Programmstart gibt es zwei Optionen: Den **Start über die Konsole** und den **Start über Doppelklick auf die JAR-Datei**. Nur beim Start über die Konsole können Fehlermeldungen direkt angezeigt werden, daher wird dieser für den ersten Start auf einem System empfohlen, solange sich die Software noch in der Beta befindet.

## Start über die Konsole (empfohlen)
Im Ordner mit den Programmdateien: `Shift + Rechtsklick`, dann im Kontextmenü die Option „PowerShell-Fenster hier öffnen“.

Es öffnet sich ein Konsolenfenster. In diesem den Befehl `java -jar "digsite-visualization-0.3.1.jar"` eingeben und Enter drücken.

Es erscheint eine größere Textmenge, welche den Start des Servers signalisiert. Unter Umständen muss der **Netzwerkzugriff für Java erlaubt** werden.

Anschließend müsste sich im Standardbrowser (je nach System Chrome, Firefox, Internet Explorer, ...) eine neue Seite öffnen mit der Adresse `localhost:2020` und der Überschrift „**3D-Visualisierung paläolithischer Grabungsdaten**“. Wenn dies der Fall ist, wurde das Programm ordnungsgemäß gestartet und erwartet  Nutzereingaben.

Falls dies nicht der Fall ist, senden Sie bitte einen Fehlerbericht (siehe Abschnitt „Fehlerberichte“).

## Start über JAR-Datei

Auf die Datei _„digsite-visualization-0.3.1.jar“_ einen Doppelklick ausführen und warten.

Anschließend müsste sich im Standardbrowser (je nach System Chrome, Firefox, Internet Explorer, ...) eine neue Seite öffnen mit der Adresse `localhost:2020` und der Überschrift „**3D-Visualisierung paläolithischer Grabungsdaten**“. Wenn dies der Fall ist, wurde das Programm ordnungsgemäß gestartet und erwartet  Nutzereingaben.

Falls dies nicht der Fall ist, führen Sie bitte den oben beschriebenen Start über die Konsole durch und senden Sie gegebenenfalls einen Fehlerbericht (siehe Abschnitt „Fehlerberichte“).

# Weboberfläche

Hier können die Basisdaten für die Visualisierung hinterlegt werden. Benötigt werden der Pfad zur Datenbank, der Name der Tabelle sowie Kürzel und Jahr der Grabung für die Fundnummern.

Der **Pfad zur Datenbank** kann durch `Shift + Rechtsklick` auf die Access-Datei und dann „Als Pfad kopieren“ im Kontextmenü erhalten werden. Danach auf der Weboberfläche in das Feld „Pfad zur Datenbank“ einfügen.

Der **Name der Tabelle** muss exakt dem Tabellennamen in der Datenbank entsprechen.

Das **Kürzel** und das **Jahr** werden für die Generierung der Fundnummern verwendet. Sollten diese nicht bekannt sein, können für Testzwecke das Kürzel „XYZ“ und das Jahr „20“ verwendet werden.

Soll nur ein **Teilbereich** dargestellt werden, kann dies hier bereits eingegrenzt werden. X, Y und Z entsprechen den Koordinaten in der Datenbank. Ein kleinerer Bereich kann die Ladezeit verkürzen und die Performance verbessern, ist allerdings nicht notwendig. Der Bereich kann später in der Visualisierung neu gesetzt werden.

Durch Klick auf **„Visualisierung starten“** wird ein neues Fenster geöffnet. Hier wird gegebenenfalls die DirectX Runtime installiert, dazu bitte den Anweisungen im Installationsfenster folgen.

# Visualisierung

Das **Visualisierungsprogramm** öffnet sich nach Klick auf „Visualisierung starten“. Es kann dabei zu längeren Ladezeiten kommen. Wenn das Laden abgeschlossen ist, sollte einmal in der Visualisierung geklickt werden, um die Anwendung zu fokussieren.

Wird am oberen Bildschirmrand eine **rote Fehlermeldung** angezeigt, so weist diese auf ein mögliches Problem in der Anzeige hin. Die möglichen Fehlermeldungen sind:

* **„Warnung: Es ist ein unbekannter Fehler aufgetreten.“**: In diesem Fall bitte einen Fehlerbericht absenden (siehe oben).
* **„Warnung: Die eingegebenen Daten für die Achsenbeschränkung sind ungültig!“**: Die Beschränkung der Ansicht muss als Zahl mit Nachkommastellen eingegeben werden. Bitte die Eingabe überprüfen und erneut absenden.
* **„Warnung: Fehler bei der Verbindung zur Datenbank!“**: Der Server findet die Datenbankdatei nicht. Bitte überprüfen, ob diese am angegebenen Ort verfügbar ist.
* **„Warnung: Fehler bei der JSON-Datenverarbeitung!“**: In diesem Fall bitte einen Fehlerbericht absenden (siehe oben).
* **„Warnung: Koordinaten konnten nicht konvertiert werden! Bitte Eingaben und/oder Datenbank prüfen.“**: Dieser Fehler deutet auf Probleme in der Datenbank hin. Es sollte überprüft werden, ob die Eingaben in den Spalten X, Y und Z Zahlen sind.
* **„Warnung: Mindestens ein Element wurde zu GH -1 zugeordnet, da der Eintrag GH nicht eindeutig war.“**: Einer oder mehrere Einträge in der Datenbank hatten einen Eintrag in der Spalte GH, den der Server nicht verarbeiten konnte (weder OF, noch eine Zahl enthalten). Trotz dieses Fehlers kann die Visualisierung verwendet werden. Die betroffenen Funde können über den Filter „Geologische Horizonte“ mit dem GH -1 ein- und ausgeblendet werden.

In der Mitte des Bildschirms werden die **visualisierten Daten** angezeigt. Mit gedrückter rechter Maustaste kann die Ansicht rotiert und geschwenkt, mit dem Mausrad gezoomt werden. Der Pfeil links unten zeigt immer nach Norden.

Auf der linken Seite lassen sich die Horizonte und Funde **filtern**.

Im unteren Bereich der Anwendung finden sich verschiedene **Anzeigemodi**. Die Button-Beschriftungen beschreiben immer den aktuellen Zustand und wechseln bei einem Klick. Es kann ein **Koordinatensystem** ein- und ausgeblendet werden.

Der **Infomodus** zeigt über jedem Einzelfund einen roten Kreis an. Wird dieser angeklickt, so öffnet sich auf der rechten Seite ein Fenster mit Detailinformationen zu diesem Fund. Die Infobox des ausgewählten Funds kann auch beim Beenden des Infomodus geöffnet bleiben.

Über den Button **„Profil hinzufügen“** können Koordinaten für beliebige Flächen eingegeben und die Flächen im Anschluss angezeigt werden. Diese Funktion ist dazu gedacht, Profile anzulegen, die zwei Flächen verbinden. Sobald die Visualisierung aktualisiert wird, verschwinden die manuell eingegebenen Profile.

Über die Felder am unteren Rand kann die **Begrenzung des Anzeigebereichs** festgelegt werden. Diese Eingaben werden erst mit Klick auf „Visualisierung aktualisieren“ aktiv, da die Daten neu vom Server geladen werden müssen. Werden keine Werte eingegeben, so wird der komplette Inhalt der geladenen Tabelle visualisiert.

Im unteren rechten Eck lassen sich die **Kameraeinstellungen** verändern. Dabei kann zwischen einem **perspektivischen** und einem **orthografischen** Darstellungsmodus gewechselt werden.

Außerdem kann statt der **fixierten Kamera** eine **freie Kamera** verwendet werden. Diese wird mit WASD gesteuert, wobei die Höhe mit Q und E verändert werden kann. Mit gedrückter Maustaste kann die Kamera gedreht und geschwenkt werden. **Achtung:** Mit der freien Kamera kann man leicht die Orientierung verlieren. Um schnell zur Visualisierung zurückzufinden, eignen sich die Schnellansichten.

Die **Schnellansichten** sind voreingestellte Ansichten, die über die vier unteren Buttons aufgerufen werden können. Sie funktionieren für alle Kameramodi (gegebenenfalls muss im orthografischen Modus herausgezoomt werden, um die komplette Visualisierung zu sehen).

Um die Anwendung zu **beenden** gibt es einen Button in der rechten oberen Ecke. Dieser beendet die Visualisierung und den Server. Die noch im Browser geöffnete Webseite kann geschlossen werden.

***

# [EN] Prerequisites

The system needs to have **Java** installed and associated with JAR files (https://java.com). If it is unclear if Java is installed the program should be started using the console (see below). Should Java not be installed this shows an error message.

The visualization requires **DirectX Runtime**. This will be installed on the first start of the visualization if not already present.

The application uses **port 2020** and thus requires this port to be free. If this is unclear the program should be started using the console (see below). Should the port be in use this shows an error message.

# Error Logs

The server log in the folder _logs/digsite-visualization-log.log_ can be checked in case of an error or crash to check the recorded error messages.

Should you encounter an unexplained error you can help the project by creating an [issue](https://github.com/SelinaAndrews/FundUS/issues) and attaching your log file.

# Starting the Program

There are two ways to start the program: **using the console** or **double clicking on the JAR file**. Only when the program is started using the console error messages will be displayed directly. Therefore it is recommended to use the console option for the first start of the program on a system while the software is still under development.

## Using the Console (recommended)

Navigate to the folder containing the program files and use `Shift + Right Click` on the folder background to open the context menu. Click on “Open PowerShell window here”.

In the console window that opens enter the command `java -jar "digsite-visualization-0.3.1.jar"` and press Enter.

A block of text appears which signals the start of the server. It is possible that you need to **allow network access for Java**.

Once the server has started, your standard web browser (e.g. Chrome, Firefox, Internet Explorer, …) should open a new page with the address localhost:2020 and the title “**3D Visualization of Palaeolithic Excavation Data”**. This signals that the program has been started properly and is waiting for user input.

Should this not be the case, please report an error (see section “Error Logs”).

## Using the JAR File

Double click on the file „_digsite-visualization-0.3.1.jar_“ and wait.

Once the server has started in the background, your standard web browser (e.g. Chrome, Firefox, Internet Explorer, …) should open a new page with the address localhost:2020 and the title “**3D Visualization of Palaeolithic Excavation Data**”. This signals that the program has been started properly and is waiting for user input.

Should this not be the case, please try starting the program via the console as described above.

# Web Interface

The web interface allows the user to enter the base data for the visualization. The path of the database, name of the table as well as the short sign and year of the excavation used in the finding numbers are required.

The **path of the database** can be found by using `Shift + Right Click` on the Access file and choosing the option “Copy as Path” from the context menu. This can then be pasted into the field “Path of Database” on the web interface.

The **name of the table** needs to match the name used in the database exactly.

The **short sign** and **year** are used as a prefix when generating finding numbers.

If you want to **limit the area displayed** in the visualization, you can enter coordinates for X, Y and Z as they are used in the database. Selecting a smaller area can improve the loading time and performance, but it is not required. The area displayed can be changed in the visualization once it has been started.

By clicking on “**Start Visualization**” a new window opens. This might prompt you to install DirectX Runtime on its first start. To do this, please follow the instructions in the installation window.

# Visualization

The **visualization software** opens once “Start Visualization” is clicked. It might take a while to load the data from the database. Once it has finished loading, please click once in the visualization window to focus the application.

Possible **error messages** are displayed in red at the top of the screen:

* **“Warning: An unknown error has occurred”**: Please create an issue and attach your error log (see “Error logs”).
* **“Warning: Invalid axis limitation values”**: Limitations for the area displayed need to be entered as numbers with decimal places. Please check your input and request the data again.
* **“Warning: Database connection could not be established”**: The server is unable to find the database. Please check if you have specified the correct location.
* **“Warning: Error in processing the JSON data”**: Please create an issue and attach your error log (see “Error logs”).
* **“Warning: Unable to convert coordinates. Please check input and/or database.”**: This error might hint at problems in the database. Please check if the columns X, Y and Z contain numbers only.
* **“Warning: At least one element had an inconclusive GH entry and has been assigned to GH -1.”**: One or more entries in the database had an entry in the column GH that could not be processed by the server. The visualization can still be used, as the affected elements are separated to the GH -1. They can be turned on or off by using the filter for geological horizons.

In the middle of the screen the **visualized data** is displayed. By clicking and holding the right mouse button the view can be rotated. Using the mouse wheel, you can zoom in and out. On the bottom left there is an arrow that always points north.

On the left there are the **filters** for geological horizons and findings.

In the lower part of the screen there are buttons for different **view modes**. The button label always identifies the current state and changed when clicked. You can also toggle a **coordinate system**.

The **info mode** displays a red circle on each finding. When clicked it opens an information box on the right with details about this finding. The box stays open until closed even when leaving the info mode.

The button “**Add Profile**” allows you to specify coordinates for arbitrary surfaces which are then rendered. This can be used to add profiles to the visualization that connect two geological horizons. When the visualization is reloaded, the manually added profiles are lost.

Using the input boxes at the bottom you can specify **limits for each axis**. Only findings and geological horizon measurements within these limits will be displayed once the visualization has been reloaded. If you leave these blank, the whole data set from the table will be displayed.

To the lower right you can change the **camera settings**. This includes changing between **perspective** and **orthographic** mode.

Additionally, you can use a **free camera** instead of the default **fixed camera**. The free camera is moved using the WASD keys and its height can be changed using Q and E. By clicking and dragging you can rotate the camera. Should you want to return to the data quickly, use the quick view buttons.

The **quick view buttons** allow you to set the camera to one of four preset viewpoints. They work with all camera modes (when using the orthographic camera mode, you might need to zoom out further to see the whole visualization).

To quit the visualization, use the “**Quit**” button in the upper right corner. This stops both the visualization and the server. You can then close the website in your browser.
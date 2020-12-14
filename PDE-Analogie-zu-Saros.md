# Entwicklung
Das PDE Beispiel wurde zuallererst als ein einteiliges Eclipse Plugin mit einer einfachen JAR-Datei (json-simple.jar) erstellt.

In Saros wurde das Frontend (Saros-eclipse) vom Core (Saros-core) getrennt, um auch verschiedene IDE-Frontends zu unterstützen. Diese Separierung wurde im PDE-Beispiel ebenfalls vorgenommen. Dabei wurde ein "Core"-Plugin generiert, das ein JSON-Object erzeugt und als String in JSON-Format zurückgibt. Für die Erzeugung des JSON-Objects werden Funktionen der json-simple.jar verwendet.

![Project folder tree](https://github.com/swp-saros/pde-gradle/blob/master/img/pde-example%20working%20tree.PNG)

# Manifest.MF Änderungen
## Vor der Separierung
Vor der Änderung sah das Manifest des einteilligen Plugins folgendermaßen aus:

![Old Manifest for all in one](https://github.com/swp-saros/pde-gradle/blob/master/img/Manifest%20old.PNG)

Das Manifest enthält über den Bundle-Classpath den Pfad zur JAR-Datei (hier im lib-Ordner). Damit die Funktionen der Jar-Datei entgültig verfügbar sind, muss in den Projekteinstellungen der Pfad zu der JAR-Datei ebenfalls deklariert werden.

![Classpath in Project Settings](https://github.com/swp-saros/pde-gradle/blob/master/img/exampleCore%20Classpath.PNG)

## Nach der Separierung
Nach der Separierung des Beispiel-Cores haben wir zwei Manifest.MF-Dateien, die verschiedenst konfiguriert sind.

### Manifest.MF des "Cores"
Der Bundle-Classpath ist der selbige, wie vorher, wobei im "Core"-Plugin der _lib_-Ordner die json-simple.jar enthalten muss. Neben dem Bundle-Classpath muss das Package, das im Frontend verwendet werden soll, per Export-Package herausgegeben werden.

![Manifest Example Core](https://github.com/swp-saros/pde-gradle/blob/master/img/Manifest%20ExampleCore.PNG)

Neben diesen Änderungen wurde der Bundle-SymbolicName angepasst, um für den Import im Frontend ein einfacheres Format zu haben.

### Manifest.MF des Frontends
Der Bundle-Classpath kann hier entfernt werden, da wir im Frontend keine JARs seperat importieren wollen. Per Require-Bundle können wir das "Core"-Plugin importieren bzw. alle Package, die im "Core" per Export-Package exportiert wurden.

![Manifest Example Frontend](https://github.com/swp-saros/pde-gradle/blob/master/img/Manifest%20ExampleFrontend.PNG)

Um die Klassen des importierten Package im Frontend zu verwenden, muss der Export-Package Name des zu verwendeten Packages im import Statement der Klasse benutzt werden.

![Import example](https://github.com/swp-saros/pde-gradle/blob/master/img/import-example.PNG)

### Json-simple.jar auch im Frontend benutzen
Hierbei geht es um die Analogie zwischen Saros.Eclipse and Saros.Core, wobei hier log4j in Saros.Core importiert und exportiert wird, sodass Saros.Eclipse das selbe log4j verwenden kann.

Damit das Beispiel Frontend die json-simple.jar verwenden kann, muss der "Core" das Bundle _org.json.simple_ exportieren und in den **Properties** vom Frontend muss der Speicherort der Jar-Datei als Classpath angegeben werden.

![Classpath Example Frontend](https://github.com/swp-saros/pde-gradle/blob/master/img/exampleFrontend%20Classpath.png)
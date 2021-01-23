# Overview

> TODO

# Allgemeines über OSGi-Bundles

Ein OSGi-Bundle unterscheidet sich von einer gewöhnlichen JAR-Datei lediglich dadurch, dass in der `META-INF/MANIFEST.MF` bestimmte OSGi-Header vorhanden sind. Genau genommen genügt es, wenn die Header `Bundle-SymbolicName` und `Bundle-Version` vorhanden sind, die das Bundle eindeutig identifizieren. Um mit dem Bundle jedoch sinnvoll arbeiten zu können, werden weitere Header benötigt, mit denen man die (syntaktische) Schnittstelle des Bundles definiert. Dazu gehören insbesondere `Import-Package`, `Export-Package` und `Require-Bundle`. Header wie `Bundle-Name` und `Bundle-Vendor` dienen lediglich der Dokumentation.

## OSGi Header
### Übersicht
Hier ist eine Übersicht über einige der möglichen OSGi-Header, die in der `MANIFEST.MF` vorkommen können. 
<dl>
    <dt> <code>Bundle-ActivationPolicy</code> </dt>
    <dd>Legt den Zeitpunkt fest, bei dem die <code>start()</code> Methode des Bundle-Activators aufgerufen wird. Normalerweise passiert das, sobald das Bundle im Zustand "resolved" ist. Mit <code>Bundle-ActivationPolicy: lazy</code> wird das so lange hinausgezögert, bis zum ersten Mal auf das Bundle zugegriffen wird.
    </dd>
    <dt> <code>Bundle-Activator</code> </dt>
    <dd>Name der Klasse (fully qualified name), die <code>org.osgi.framework.BundleActivator</code> implementiert, und deren Methoden (<code>start</code> und <code>stop</code>) von OSGi aufgerufen werden, wenn das Bundle gestartet oder gestoppt wird. Dies gibt dem Bundle die Möglichkeit, Datenstrukturen zu initialisieren, Services zu registrieren, etc. und hinterher wieder "aufzuräumen".
    </dd>
    <dt> <code>Bundle-ClassPath</code> </dt>
    <dd>Gibt den Classpath für Ressourcen innerhalb des Bundles an (comma-separated list). Default ist <code>.</code>.
    </dd>
    <dt> <code>Bundle-Localization</code> </dt>
    <dd>Gibt an, wo sich die localization files des Bundles befinden. Default ist <code>OSGI-INF/I10N/bundle</code>.
    </dd>
    <dt> <code>Bundle-ManifestVersion</code> </dt>
    <dd>Version der OSGi-Spezifikation. Default-Wert ist 1 und bedeutet OSGi R3, Version 2 steht für OSGi R4. Meistens wird Version 2 verwendet.
    </dd>
    <dt> <code>Bundle-Name</code> </dt>
    <dd>Name des Bundles (human-readable).
    </dd>
    <dt> <code>Bundle-RequiredExecutionEnvironment</code> </dt>
    <dd>Erforderliche JVM Version. Es können mehrere Werte angegeben werden.
    </dd>
    <dt> <code>Bundle-SymbolicName</code> </dt>
    <dd>Eindeutiger Name, der das Bundle in Verbindung mit <code>Bundle-Version</code> identifiziert. Nach Konvention der umgekehrte Domain-Name. 
    <dl>
        <dt> <code>singleton</code> </dt>
        <dd>Normalerweise können mehrere Versionen des gleichen Bundles parallel in OSGi installiert und ausgeführt werden. Durch die Deklaration als Singleton wird dies verhindert, sodass nur noch höchstens eine Version des Bundles gleichzeitig in OSGi existiert. Wichtig ist das unter anderem bei der Arbeit mit der Equinox Extension Registry. <br> Beispiel: <code>Bundle-SymbolicName: saros.eclipse;singleton:=true</code></dd>
    </dl>
    </dd>
    <dt> <code>Bundle-Vendor</code> </dt>
    <dd>Vendor des Bundles. Dient nur der Dokumentation.
    </dd>
    <dt> <code>Bundle-Version</code> </dt>
    <dd>Version des Bundles. <br>
        Konvention: <code>major.minor.micro.qualifier</code> wobei
        <ul>
            <li><code>major</code>: neue Version mit inkompatiblen API-Änderungen
            </li>
            <li><code>minor</code>: neue Version, die abwärtskompatibel ist
            </li>
            <li><code>micro</code>: interne Veränderungen, die die API nicht verändern (z.B. bugfixes)
            </li>
            <li><code>qualifier</code>: kleine interne Änderungen oder Anmerkungen zum build (z.B. snapshot, milestone, alpha, beta, etc.)
            </li>
        </ul>
    </dd>
    <dt> <code>Export-Package</code> </dt>
    <dd>Aufzählung von Packages, die von dem Bundle exportiert werden (comma-separated list). Zusätzlich zum Package-Name kann jeweils eine Versionsnummer angegeben werden. <br> Beispiel: <code>Export-Package: org.apache.felix.service.command;version="1.0.0"</code>
    <dl>
        <dt> <code>uses</code> </dt>
        <dd>Die "uses" Direktive dient dazu, die Dependencies eines exportierten Packages A anzugeben, die auch von Nutzern von Package A importiert werden müssen. Dies ist z.B. dann sinnvoll, wenn eine Methode aus Package A ein Objekt einer Klasse zurückgibt, die in einem Package B definiert ist. Nutzer von Package A müssen dann auch Package B importieren. <br> Beispiel: <code>Export-Package: saros; uses:="org.eclipse.core.runtime"</code></dd>
    </dl>
    </dd>
    <dt> <code>Import-Package</code> </dt>
    <dd>Aufzählung von Packages, die von dem Bundle importiert werden (comma-separated list). Es kann zusätzlich ein Bereich von Versionsnummern angegeben werden. Runde Klammern bedeuten, dass die Version nicht inbegriffen ist, eckige Klammern schließen die angegebene Version mit ein. Werden keine Klammern angegeben, wird die Versionsnummer als Minimum betrachtet. <br> Beispiel: <code>Import-Package: org.apache.felix.service.command;version="[1.0,2)"</code>
    </dd>
    <dt> <code>Require-Bundle</code> </dt>
    <dd>Aufzählung von Bundles, von denen das Bundle abhängig ist (symbolic names). Es werden automatisch alle Packages importiert, die von den genannten Bundles exportiert werden.
    <dl>
        <dt> <code>optional</code> </dt>
        <dd>Optionale Dependencies (Imports oder Requires) halten ein Bundle nicht davon ab, in den "resolved"-Zustand überzugehen. Es muss daher bei der Programmierung darauf geachtet werden, dass das Bundle gegebenenfalls mit class loading errors umgehen kann. <br> Beispiel: <code>Require-Bundle: org.eclipse.jdt.core;resolution:=optional</code>
        </dd>
    </dl>
    </dd>
</dl>

### Import-Package vs. Require-Bundle
Bei Import-Package ist es egal, aus welchem Bundle die Packages stammen. Daher ist diese Variante etwas flexibler. Nachteil ist, dass jedes Package einzeln aufgelistet werden muss. Bei Require-Bundle werden alle Packages der Bundles importiert. Ist eines der Bundles nicht verfügbar, kann das Bundle nicht in den Zustand "resolved" übergehen, selbst wenn die erforderlichen Packages von anderen Bundles zur Verfügung gestellt werden können. Das heißt, die Kopplung zwischen den Bundles ist stärker, aber das Bundle weiß genau, welche Implementierung es bekommt.

## Bundle-Lifecycle
OSGi-Bundles durchlaufen mit der Zeit verschiedene Zustände. Diese sind hier zusammengestellt:
<dl>
    <dt> <code>Installed</code> </dt>
    <dd>Das Bundle ist installiert. Im nächsten Schritt werden die Abhängigkeiten des Bundles aufgelöst.
    </dd>
    <dt> <code>Resolved</code> </dt>
    <dd>Das Bundle ist installiert und alle Dependencies des Bundles sind erfüllt (d.h. diese sind ebenfalls im Zustand "resolved"). Das Bundle kann gestartet werden. Wird die ActivationPolicy "lazy" verwendet, wird die start Methode des Bundle-Activators so lange nicht aufgerufen, bis zum ersten Mal auf das Bundle zugegriffen wird. 
    </dd>
    <dt> <code>Starting</code> </dt>
    <dd>Im Übergangszustand "starting" wird die start Methode des BundleActivators ausgeführt.
    </dd>
    <dt> <code>Active</code> </dt>
    <dd>Die start Methode wurde erfolgreich ausgeführt und das Bundle ist einsatzbereit.
    </dd>
    <dt> <code>Stopping</code> </dt>
    <dd>Das Bundle geht in den Zustand "resolved" über. Die stop Methode wird ausgeführt. Solange diese läuft, bleibt das Bundle im Zustand "stopping".
    </dd>
    <dt> <code>Uninstalled</code> </dt>
    <dd>Das Bundle wurde deinstalliert. Es ist zwar noch im System bekannt, aber kann nicht mehr verwendet werden.
    </dd>
</dl>

# Erstellung eines Bundles

## Hello World

> TODO

## Bundle aus externer Library erstellen
Für den Fall, dass man bestehende Libraries in Form von JAR-files in OSGi-Bundles umwandeln möchte, gibt es verschiedene Herangehensweisen. Da das für unser Softwareprojekt von Interesse sein kann, sind zwei der Möglichkeiten hier aufgeführt.

### Bundle by injection
Bei diesem Ansatz werden lediglich die OSGi-Header zum Manifest der JAR Datei hinzugefügt. Die Library kann anschließend als OSGi-Bundle verwendet werden.

Es gibt allerdings Situationen, bei denen das nicht funktioniert. Das ist dann der Fall, wenn Code aus einer JAR auf Objekte aus einer anderen JAR zugreifen muss und sich dabei auf package-visibility verlässt. Ohne OSGi gäbe es von jedem Package genau eine Version, da immer derselbe class loader verwendet wird. OSGi gibt jedem Bundle seinen eigenen class loader, wodurch es mehrere Versionen des gleichen Packages geben kann, die folglich untereinander keine package-visibility haben. Es ist also stark von der Implementierung abhängig, ob es zu Problemen kommen kann. In solchen Fällen bietet es sich an, die betreffenden JARs in einem Bundle zusammenzufassen.

Es kann aber noch weitere Schwierigkeiten geben, wenn es um Lizenzen oder signierte JARs geht, denn bei diesem Ansatz werden die JARs inhaltlich verändert. Abhilfe kann dabei der nächste Ansatz schaffen.

### Bundle by wrapping
Bei diesem Ansatz werden die JARs in einem neuen Bundle zusammengefasst, also die JAR-files direkt in das neue Bundle kopiert und die Manifest-Datei ergänzt.

Hierbei muss man sich Gedanken machen, wie das neue Bundle dann ausgeliefert werden soll. Eine Möglichkeit ist das JAR Format. Das bedeutet, es gibt eine JAR Datei, in der wiederum JAR Dateien enthalten sind. Das ist im Hinblick auf Speicherplatz ineffizient, da nested JARs vom OSGi-Framework erst extrahiert werden müssen, bevor sie verwendet werden können, denn java class loaders können nested JARs nicht direkt laden. Außerdem können standard java compiler nicht gegen nested JARs kompilieren (javac und PDE können mit classpaths, die nested JARs beinhalten, nicht umgehen). Alternativ kann das Bundle als Ordner exportiert werden. Die Installation solcher Bundles wird allerdings nicht von allen Frameworks unterstützt.

# OSGi in Saros

> TODO
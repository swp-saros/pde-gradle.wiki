# Erläuterungen zu den tasks in den build.gradle-Dateien von Saros:

Wenn man herausfinden möchte worum es sich bei einem bestimmten task `<task>` handelt, kann man den Gradle-Befehl `./gradlew help --task <task>` benutzen.

## sarosEclipse
Führt den Befehl zur Erzeugung der eclipse-jar indirekt (durch Abhängigkeit) aus und kopiert die beiden Ausgabe-Jar-Dateien von `Core` und `Eclipse` in das `build` Verzeichnis.
```gradle
    register("sarosEclipse", Copy::class) {
        dependsOn(
                ":saros.core:test",
                ":saros.eclipse:test",
                ":saros.eclipse:jar")

        group = "Build"
        description = "Builds and tests all modules required by Saros for Eclipse"

        from(project(":saros.core").tasks.findByName("jar"))
        from(project(":saros.eclipse").tasks.findByName("jar"))
        into("build/distribution/eclipse")
    }
```
`register()` erstellt einen neuen Task. Dabei ist es ist effizienter als `create()` weil es *lazy* ist und die Erstellung und
Konfiguration des Tasks verschiebt, bis er gebraucht wird ([Quelle](https://stackoverflow.com/questions/53654190/what-is-the-difference-between-registering-and-creating-in-gradle-kotlin-dsl/53654412#53654412)). Es kann außerdem nur im TaskContainerScope (`tasks {...}`) aufgerufen werden.

`Copy::class` Ein Task-Typ zum Kopieren von Dateien (`from()` source `into()` target) ([Quelle](https://docs.gradle.org/current/javadoc/org/gradle/api/tasks/Copy.html). Dabei implementiert der Typ `Copy` die Gradle API für ein Task mit Hilfe der [hier](https://gradle.github.io/kotlin-dsl-docs/api/org.gradle.api.tasks/index.html) aufgeführten Annotationen. Eigene Tasks lassen sich wie [hier](https://docs.gradle.org/current/userguide/custom_tasks.html#sec:writing_a_simple_task_class) gezeigt schreiben.

`dependsOn()` führt dazu, dass die entsprechenden Tasks automatisch ausgeführt werden bevor der parent-task (der eigentlich aufgerufen wurde) gestartet wird.

## cleanAll
Führt für alle Subprojekte (Eclipse, Intellij,...) den Task `<subprojekt>:clean` aus.
```gradle
    register("cleanAll") {
        dependsOn(subprojects.map { ":${it.name}:clean" })

        group = "Build"
        description = "Utility task that calls 'clean' of all sub-projects"
    }
```

Der `clean` Task ist Teil des `base` plugins [https://docs.gradle.org/current/userguide/base_plugin.html] und entfernt den Ordner der durch `Project.getBuildDir()` spezifiziert wird.

## cleanGenerateLibAll
Rekursives löschen vorhandener "lib/"-Ordner durch den Kotlin Befehl [deleteRecursively](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.io/java.io.-file/delete-recursively.html)
```gradle
    register("cleanGenerateLibAll") {
        doLast {
            project(":saros.eclipse").file("lib").deleteRecursively()
            project(":saros.core").file("lib").deleteRecursively()
            project(":saros.stf").file("lib").deleteRecursively()
            project(":saros.stf.test").file("lib").deleteRecursively()
        }
    }
```

Beispielausgabe von `project(":saros.eclipse").file("lib")`: `/home/beach/Dokumente/Uni/Informatik_BA/SWP_Grosse_Codebasis/saros/eclipse/lib`

## core:eclipse
```gradle
sourceSets {
    main {
        java.srcDirs("src", "ext-src")
        resources.srcDirs("src")
        resources.exclude("**/*.java")
    }
    test {
        java.srcDirs("test/junit")
    }
}
```
`sourceSets` gruppieren die Quelltexte logisch. `java` bezieht sich auf java-code, der vom java-compiler kompiliert wird (siehe [hier](https://docs.gradle.org/current/dsl/org.gradle.api.tasks.SourceSet.html#org.gradle.api.tasks.SourceSet:java)) und `resources` auf non-Java-Ressourcen, die in das Ressourcen-Output-Directory kopiert werden) (siehe [hier](https://docs.gradle.org/current/dsl/org.gradle.api.tasks.SourceSet.html#org.gradle.api.tasks.SourceSet:resources)).

`main` ist der *default* der *sourceSet*s, wird durch das Java-Plugin erstellt, und implizit genutzt, wenn z.B. nur `compileJava` aufgerufen wird (anstatt `compileMainJava`) ([Quelle](https://docs.gradle.org/current/userguide/building_java_projects.html#sec:java_source_sets)).

## core:dependencies
```gradle
dependencies {
    implementation(project(":saros.core"))
    // This is a workaround for https://github.com/saros-project/saros/issues/1086
    implementation("org.eclipse.platform:org.eclipse.urischeme:1.1.0")
    testImplementation(project(path = ":saros.core", configuration = "testing"))
}
```
`implementation` puts the following dependency into both the classpaths of compile and runtime instead of `compileOnly` and `runtimeOnly` [https://tomgregory.com/gradle-implementation-vs-compile-dependencies/].

Siehe auch [hier](https://docs.gradle.org/current/userguide/declaring_dependencies_between_subprojects.html).
# Добавление module-info.java в jvm-javafx-app

Добавляем файл module-info.java с содержимым:
```
module jvm.javafx.app {
    requires kotlin.stdlib;
    requires java.desktop;
    requires plot.api.jvm;
    requires plot.stem.jvm;
    requires javafx.graphics;
    requires javafx.swing;
    requires platf.jfx.swing.jvm;
}
```
В расположение:
```
jvm-javafx-app
│   build.gradle.kts
│   README.md
└───src
    └───main
        └───kotlin
                HelloLetsPlotApp.kt
                module-info.java`
```

## Ошибки при переводе на JPMS

1. 
IDEA ругается на module-info.java, т.к. версия JVM проекта 8, а поддержка модулей появиласть только в Java 9.

**Действие:**
Поднимаем версию до 9 в Language Level проекта.

2. 
При сборке проекта появляется ошибка вида:
`Cannot cast org.jetbrains.kotlin.gradle.tasks.KotlinCompile_Decorated to org.gradle.api.tasks.compile.AbstractCompile`
Ошибка описана в [IDEA-309824](https://youtrack.jetbrains.com/issue/IDEA-309824)

**Действие:**
Добавляем в build.gradle.kts плагин `id( "org.javamodularity.moduleplugin") version "1.8.12"`

3. 
При сборке появляется ошибка:
`Could not find or load main class HelloLetsPlotApp`

**Действие:**
Добавляем в build.gradle.kts, в application строку, указывающую на основной модуль:
`mainModule.set(moduleName)`

4. 
Сталкиваемся с ошибкой запрета объявления классов вне пакетов в модольных проектах:
`Caused by: java.lang.module.InvalidModuleDescriptorException: HelloLetsPlotApp$Companion.class found in top-level directory (unnamed package not allowed in module)`

**Действие:**
Помещаем HelloLetsPlotApp в пакет `package jvm.javafx.app`

5. 
Ошибки стали следующими:
```
Caused by: java.lang.RuntimeException: Exception in Application start method
Caused by: java.lang.NoClassDefFoundError: kotlin/jvm/internal/Intrinsics
Caused by: java.lang.ClassNotFoundException: kotlin.jvm.internal.Intrinsics
```

**Действие:**
По советам из [stackoverflow](https://stackoverflow.com/questions/44197521/gradle-project-java-lang-noclassdeffounderror-kotlin-jvm-internal-intrinsics/58624653#58624653), чтобы проект находил stdlib в classpath добавлен блок:
```
tasks.withType<Jar> {
    // Otherwise you'll get a "No main manifest attribute" error
    manifest {
        attributes["Main-Class"] = "jvm.javafx.app.HelloLetsPlotApp"
    }

    // To avoid the duplicate handling strategy error
    duplicatesStrategy = DuplicatesStrategy.EXCLUDE

    // To add all of the dependencies
    from(sourceSets.main.get().output)

    dependsOn(configurations.runtimeClasspath)
    from({
        configurations.runtimeClasspath.get().filter { it.name.endsWith("jar") }.map { zipTree(it) }
    })
}
```

6.
При запуске приложения из IDEA возникают ошибки вида:
```
Caused by: org.gradle.process.internal.ExecException: Process 'command 'D:\Util\JDK\Corretto11\jdk11.0.18_10\bin\java.exe'' finished with non-zero exit value 1
	at org.gradle.process.internal.DefaultExecHandle$ExecResultImpl.assertNormalExitValue(DefaultExecHandle.java:415)
	at org.gradle.process.internal.DefaultJavaExecAction.execute(DefaultJavaExecAction.java:52)
```
В настоящий момент не решенная проблема.
[In progress]
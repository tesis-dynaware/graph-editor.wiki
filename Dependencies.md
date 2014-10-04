This tutorial covers how to get the graph editor jars and their dependencies on your classpath.

### Build tools

The easiest way to do this is using a build tool like maven or gradle. The graph editor jars will be downloaded and linked to your project automatically.

#### Maven

#### Gradle

Add the following dependency:

```
dependencies {
    compile 'de.tesis.dynaware:de.tesis.dynaware.grapheditor.core:1.0.0'
}
```

For example, here is a complete build.gradle file:

```
apply plugin: 'java'

sourceCompatibility = 1.8
version = '1.0'

repositories {
    mavenCentral()
}

dependencies {
    compile 'de.tesis.dynaware:de.tesis.dynaware.grapheditor.core:1.0.0'
}
```
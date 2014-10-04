This tutorial covers how to get the graph editor jars and their dependencies.

### Build tools

The easiest way to do this is using a build tool, such as [Maven](http://maven.apache.org/) or [Gradle](http://www.gradle.org/). The graph editor jars will then be downloaded and linked to your project automatically.

#### Maven

Add the following dependency to your pom.xml file:

```
<dependency>
    <groupId>de.tesis.dynaware</groupId>
    <artifactId>de.tesis.dynaware.grapheditor.core</artifactId>
    <version>1.0.0</version>
</dependency>
```

#### Gradle

Add the following lines to your build.gradle file:

```
repositories {
    mavenCentral()
}

dependencies {
    compile 'de.tesis.dynaware:de.tesis.dynaware.grapheditor.core:1.0.0'
}
```
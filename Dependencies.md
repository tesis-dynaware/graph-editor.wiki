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

For example, here is a complete pom.xml file:

```
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>my.group.id</groupId>
    <artifactId>my.artifact.id</artifactId>
    <version>1.0</version>

    <dependencies>
        <dependency>
            <groupId>de.tesis.dynaware</groupId>
            <artifactId>de.tesis.dynaware.grapheditor.core</artifactId>
            <version>1.0.0</version>
        </dependency>
    </dependencies>

</project>
```

#### Gradle

Add the following dependency to your build.gradle file:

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
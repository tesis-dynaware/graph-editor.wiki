This tutorial covers how to add the graph editor jars to your project.

### Maven

Add the following dependency to your pom.xml file:

```
<dependency>
    <groupId>de.tesis.dynaware</groupId>
    <artifactId>de.tesis.dynaware.grapheditor.core</artifactId>
    <version>1.0.0</version>
</dependency>
```

### Gradle

Add the following lines to your build.gradle file:

```
repositories {
    mavenCentral()
}

dependencies {
    compile 'de.tesis.dynaware:de.tesis.dynaware.grapheditor.core:1.0.0'
}
```

### Adding manually

If you do not use Maven or Gradle, you can download the [demo](https://github.com/tesis-dynaware/graph-editor/releases) and manually add the entire contents of the __libs__ directory to your classpath.

Using Eclipse for example, this is done via

```
Project -> Properties -> Java Build Path -> Libraries -> Add External Jars
```
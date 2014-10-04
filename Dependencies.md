The easiest way to add the graph editor jars to your project is via a build tool such as Maven or Gradle.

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
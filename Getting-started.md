## Getting started

### Prerequisites
This application is written with JDK8 in mind. If you don't have a Java Development Kit installed you can download it from [Oracle](http://www.oracle.com/technetwork/java/javase/downloads/index.html).

### Compile from sources
-  `git clone` or download this repo.
-  Open a terminal in the directory where the sources are stored.
-  Execute `mvn install -DskipTests` . The .jar file will be in the target folder.

### Add to your project

You can easily add to your existing project through Maven or Gradle.

#### Maven

1) Add the JitPack repository
```
<repositories>
	<repository>
	    <id>jitpack.io</id>
		<url>https://jitpack.io</url>
	</repository>
</repositories>
```
2) Add the dependency
```
<dependency>
    <groupId>com.github.lrusso96</groupId>
    <artifactId>feedbooks-driver</artifactId>
    <version>0.1.0</version>
</dependency>
```

#### Gradle

1) Add it in your root build.gradle at the end of repositories:
```
allprojects {
    repositories {
		maven { url 'https://jitpack.io' }
	}
}
```
2) Add the dependency
```
dependencies {
    implementation 'com.github.lrusso96:feedbooks-driver
}
```

### Examples
```
Feedbooks feedbooks = new FeedbooksBuilder().addLanguage(Language.ITALIAN).build();
feedbooks.search("Carroll");
 ```

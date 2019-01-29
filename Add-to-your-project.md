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
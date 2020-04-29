# Adding ConfigHelper to your project
For add ConfigHelper to your project, use a project manager like Maven or Gradle.

# Maven
1. Add the JitPack repository in your `pom.xml` file
```xml
<repositories>
	<repository>
	    <id>jitpack.io</id>
	    <url>https://jitpack.io</url>
	</repository>
</repositories>
```
2. Add the ConfigHelper dependency
```xml
<dependencies>
	<!-- Your others dependencies -->
	<dependency>
	    <groupId>com.github.DavidNery</groupId>
	    <artifactId>ConfigHelper</artifactId>
	    <version>master-SNAPSHOT</version>
	</dependency>
</dependencies>
```

3. Enjoy :)
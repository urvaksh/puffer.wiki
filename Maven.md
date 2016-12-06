# Maven Repository
The first step to getting puffer via Maven is adding the CodeAspect.com repository
```xml
<repositories>
....
<repository>
	<id>CodeAspect</id>
	<url>http://repo.codeaspect.com/maven2/</url>
	<layout>default</layout>
</repository>
....
</repositories>
```

# Adding puffer as a dependency
```xml
<dependencies>
	....
	<dependency>
		<groupid>com.codeaspect</groupid>
		<artifactid>puffer</artifactid>
		<version>1.0</version>
	</dependency>
	....
</dependencies>
```

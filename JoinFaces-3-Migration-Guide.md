This document is meant to help you migrate your application to JoinFaces 3.0.0 by providing thematic sections.

# Before you start
First, JoinFaces 3 requires Spring Boot 2.x and Java 8 or later. Java 6 and 7 are no longer supported. Please look at [System Requirements.](https://github.com/joinfaces/joinfaces/wiki/System-Requirements)

# Change JoinFaces parent at pom.xml
If you use joinfaces parent pom, it changed from:

```xml
    <parent>
        <groupId>org.joinfaces</groupId>
        <artifactId>jsf-spring-boot-parent</artifactId>
        <version>2.4.1</version>
        <relativePath/> <!-- lookup parent from repository -->
    </parent>
```

to:

```
    <parent>
        <groupId>org.joinfaces</groupId>
        <artifactId>joinfaces-parent</artifactId>
        <version>3.0.0.RC1</version>
        <relativePath/>
    </parent>
```

# Change JoinFaces starter dependency at pom.xml
If you use joinfaces with primefaces, it changed from:

```xml
    <dependency>
        <groupId>org.joinfaces</groupId>
        <artifactId>jsf-spring-boot-starter</artifactId>
    </dependency>
```

to:

```
    <dependency>
        <groupId>org.joinfaces</groupId>
        <artifactId>primefaces-spring-boot-starter</artifactId>
    </dependency>
```
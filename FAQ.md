### 1. How to configure [PrimeFaces Community Themes](http://www.primefaces.org/themes)?

At your pom, add the dependency :

```
    <dependency>
        <groupId>org.primefaces.themes</groupId>
        <artifactId>all-themes</artifactId>
        <version>1.0.10</version>
    </dependency>
```

and enable the repository :

```
    <repositories>  
      <repository>  
        <id>primefaces-maven-repository</id>  
        <name>PrimeFaces Maven Repository</name>  
        <url>http://repository.primefaces.org</url>  
      </repository>
    </repositories>
```

Primefaces themes are not deployed to Maven Central anymore.

### 2. How to configure phase-listener?

[Answer here.](https://github.com/joinfaces/joinfaces/issues/174)

### 3. Is it possible to use more than one joinfaces starters per application?

Yes, but you **must** use **only one** servlet container and **one** jsf implementation per application. For example, you can't mix [Tomcat](http://tomcat.apache.org) and [Jetty](http://www.eclipse.org/jetty) in the same application. You can't mix [Mojarra](https://javaserverfaces.java.net/) and [MyFaces](http://myfaces.apache.org/) too.

Unfortynately, jsf component libraries are not fully compatible. That's why JoinFaces has so many [starters.](https://github.com/joinfaces/joinfaces/wiki/JSF-Spring-Boot-Starters)

### 4. How to add custom login screen?

[Answer.](https://github.com/joinfaces/joinfaces-example/issues/58)

### 5. Why custom components are not rendered?

[Answer.](https://github.com/joinfaces/joinfaces/issues/188)

### 6. Is it possible to use joinfaces without declaring joinfaces parent pom?

[Answer.](https://github.com/joinfaces/joinfaces/issues/230)

### 7. Is it possible to change order of JsfCdiToSpringAutoConfiguration ?

[Answer.](https://github.com/joinfaces/joinfaces/issues/213)

### 8. Custom ResourceHandlerWrapper does not work?

[Answer.](https://github.com/joinfaces/joinfaces/issues/218)

### 9. Slow startup time

[Answer.](https://github.com/joinfaces/joinfaces/issues/228)

### 10. JSF files location
[Answer.](https://github.com/joinfaces/joinfaces-example/issues/90)

### 11. Improved JSF Bean testing using JoinFaces and SpringBoot
See [JoinFaces Bean Test project by *@larmic*](https://github.com/larmic/joinfaces-bean-test)

### 12. How to cache resource files?

[Answer.](https://github.com/joinfaces/joinfaces/issues/322)

### 13. Using war packaging?
[Answer.](https://github.com/joinfaces/joinfaces/issues/77)
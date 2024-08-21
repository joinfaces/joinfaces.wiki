### 1. How to configure phase-listener?

[Answer here.](https://github.com/joinfaces/joinfaces/issues/174)

### 2. Is it possible to use more than one joinfaces starters per application?

Yes, but you **must** use **only one** servlet container and **one** jsf implementation per application. For example, you can't mix [Tomcat](http://tomcat.apache.org) and [Jetty](http://www.eclipse.org/jetty) in the same application. You can't mix [Mojarra](https://javaserverfaces.java.net/) and [MyFaces](http://myfaces.apache.org/) too.

Unfortynately, jsf component libraries are not fully compatible. That's why JoinFaces has so many [starters.](https://github.com/joinfaces/joinfaces/wiki/JSF-Spring-Boot-Starters)

### 3. How to add custom login screen?

[Answer.](https://github.com/joinfaces/joinfaces-example/issues/58)

### 4. Why custom components are not rendered?

[Answer.](https://github.com/joinfaces/joinfaces/issues/188)

### 5. Is it possible to use joinfaces without declaring joinfaces parent pom?

[Answer.](https://github.com/joinfaces/joinfaces/issues/230)

### 6. Is it possible to change order of JsfCdiToSpringAutoConfiguration ?

[Answer.](https://github.com/joinfaces/joinfaces/issues/213)

### 7. Custom ResourceHandlerWrapper does not work?

[Answer.](https://github.com/joinfaces/joinfaces/issues/218)

### 8. Slow startup time

[Answer.](https://github.com/joinfaces/joinfaces/issues/228)

### 9. JSF files location
[Answer.](https://github.com/joinfaces/joinfaces-example/issues/90)

### 10. Improved JSF Bean testing using JoinFaces and SpringBoot
See [JoinFaces Bean Test project by *@larmic*](https://github.com/larmic/joinfaces-bean-test)

### 11. How to cache resource files?

[Answer.](https://github.com/joinfaces/joinfaces/issues/322)

### 1. How to upgrade primefaces themes to 1.0.10?

[Answer here.](https://github.com/joinfaces/joinfaces/issues/161)

### 2. How to configure phase-listener?

[Answer here.](https://github.com/joinfaces/joinfaces/issues/174)

### 3. Is it possible to use more than one joinfaces starters per application?

Yes, but you **must** use **only one** servlet container and **one** jsf implementation per application. For example, you can't mix [Tomcat](http://tomcat.apache.org) and [Jetty](http://www.eclipse.org/jetty) in the same application. You can't mix [Mojarra](https://javaserverfaces.java.net/) and [MyFaces](http://myfaces.apache.org/) too.

Unfortynately, jsf component libraries are not fully compatible. That's why JoinFaces has so many [starters.](https://github.com/joinfaces/joinfaces/wiki/JSF-Spring-Boot-Starters)

### 4. Why custom components are not rendered?

[Answer here.](https://github.com/joinfaces/joinfaces/issues/188)

### 5. How to add custom login screen?

[Answer here.](https://github.com/joinfaces/joinfaces-example/issues/58)




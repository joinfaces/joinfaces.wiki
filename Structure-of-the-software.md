
This software is multi-module [Gradle](https://gradle.org) project and follows [Spring Boot Reference](http://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-developing-auto-configuration.html) to create JSF Auto Configuration.

See what's inside root module:

module | Description
------------ | -------------
[joinfaces-autoconfigure](../tree/master/joinfaces-autoconfigure)	| JoinFaces Autoconfiguration for JavaxFaces, [Mojarra](https://javaserverfaces.java.net/), [MyFaces](http://myfaces.apache.org/), [OmniFaces](http://omnifaces.org/), [Weld](http://weld.cdi-spec.org/), [PrimeFaces](http://primefaces.org/), [BootsFaces](http://bootsfaces.net/), [ButterFaces](http://butterfaces.net/), [AngularFaces](http://angularfaces.net/), [Tomcat](http://tomcat.apache.org), [Jetty](http://www.eclipse.org/jetty) and [Undertow](http://undertow.io). Integration solution for [JSF](http://www.oracle.com/technetwork/java/javaee/javaserverfaces-139869.html) and [Spring Boot](http://projects.spring.io/spring-boot/) and [CDI](http://www.cdi-spec.org/) annotations.
[joinfaces-security-taglib](../tree/master/joinfaces-security-taglib)	| [Spring Security](http://projects.spring.io/spring-security/) JSF Facelet Tag support.
[joinfaces-starters](../tree/master/joinfaces-starters)	| Group of all JoinFaces Starter modules listed below.
[joinfaces-test](../tree/master/joinfaces-test)	| Utility JSF Mock classes library.
[joinfaces-tools](../tree/master/joinfaces-tools)	| Plugins for Maven and Gradle.
[src/docs/asciidoc](../tree/master/src/docs/asciidoc)	| Reference Guide Asciidoc.
[test-projects](../tree/master/test-projects)	| Test projects to build test joinfaces applications.

See what's inside joinfaces starters modules:

Basic Starters | Description
------------ | -------------
[tomcat-spring-boot-starter](../tree/master/joinfaces-starters/tomcat-spring-boot-starter)	| Joinfaces Starter for [Tomcat](http://tomcat.apache.org).
[jetty-spring-boot-starter](../tree/master/joinfaces-starters/jetty-spring-boot-starter)	| Joinfaces Starter for [Jetty](http://www.eclipse.org/jetty).
[undertow-spring-boot-starter](../tree/master/joinfaces-starters/undertow-spring-boot-starter) | Joinfaces Starter for [Undertow](http://undertow.io).
[myfaces-spring-boot-starter](../tree/master/joinfaces-starters/myfaces-spring-boot-starter)	| Joinfaces Starter for [MyFaces](http://myfaces.apache.org/).
[mojarra-spring-boot-starter](../tree/master/joinfaces-starters/mojarra-spring-boot-starter)	| Joinfaces Starter for [Mojarra](https://javaserverfaces.java.net/).
[weld-spring-boot-starter](../tree/master/joinfaces-starters/weld-spring-boot-starter)	| Joinfaces Starter for [Weld](http://weld.cdi-spec.org/).

Meta Starters | Description
------------ | -------------
[jsf-spring-boot-starter](../tree/master/jsf-spring-boot-starters/jsf-spring-boot-starter)	| Joinfaces Starter that pulls [Tomcat](http://tomcat.apache.org/) and [Mojarra](https://javaserverfaces.java.net/) and [OmniFaces 1](http://omnifaces.org) starters.

Component Starters (pulls jsf-spring-boot-starter) | Description
------------ | -------------
[primefaces-spring-boot-starter](../tree/master/joinfaces-starters/primefaces-spring-boot-starter)	| Joinfaces Starter for [PrimeFaces](http://primefaces.org) and [PrimeFaces Extensions](http://primefaces-extensions.github.io/).
[bootsfaces-spring-boot-starter](../tree/master/joinfaces-starters/bootsfaces-spring-boot-starter)	| Joinfaces Starter for [BootsFaces](http://bootsfaces.net).
[butterfaces-spring-boot-starter](../tree/master/joinfaces-starters/butterfaces-spring-boot-starter)	| Joinfaces Starter for [ButterFaces](http://butterfaces.org).
[richfaces-spring-boot-starter](../tree/master/joinfaces-starters/richfaces-spring-boot-starter)	| Joinfaces Starter for [RichFaces](https://github.com/richfaces/richfaces).
[angularfaces-spring-boot-starter](../tree/master/joinfaces-starters/angularfaces-spring-boot-starter)	| Joinfaces Starter for [AngularFaces](http://angularfaces.net).
[security-spring-boot-starter](../tree/master/joinfaces-starters/security-spring-boot-starter)	| Joinfaces Security Starter.
[omnifaces1-spring-boot-starter](../tree/master/joinfaces-starters/omnifaces1-spring-boot-starter)	| Joinfaces Starter for [OmniFaces 1.x](http://omnifaces.org/).
[omnifaces3-spring-boot-starter](../tree/master/joinfaces-starters/omnifaces3-spring-boot-starter)	| Joinfaces Starter for [OmniFaces 3.x](http://omnifaces.org/). Pulls [Weld](http://weld.cdi-spec.org) starter.

Extra Starters | Description
------------ | -------------
[rewrite-spring-boot-starter](../tree/master/joinfaces-starters/rewrite-spring-boot-starter)	| Joinfaces Starter for [Ocpsoft Rewrite](https://www.ocpsoft.org/rewrite/).
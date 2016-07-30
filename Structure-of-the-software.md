
This software is multi module [Maven](http://maven.apache.org) project and follows [Spring Boot Reference](http://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-developing-auto-configuration.html) to create JSF Auto Configuration.

See what's inside root module:

module | Description
------------ | -------------
[jsf-spring-boot-parent](../tree/master/jsf-spring-boot-parent)	| Parent Project of all modules. Defines properties, dependencyManagement, dependencies and pluginManagement. Defines also quality checks with [Checkstyle](http://checkstyle.sourceforge.net/), [PMD](https://pmd.github.io/), [CPD](https://pmd.github.io/), [Cycles](https://github.com/andrena/no-package-cycles-enforcer-rule), [FindBugs](http://findbugs.sourceforge.net/).
[jsf-spring-boot-integration](../tree/master/jsf-spring-boot-integration)	| Integration solutions for [JSF](http://www.oracle.com/technetwork/java/javaee/javaserverfaces-139869.html) and [Spring Boot](http://projects.spring.io/spring-boot/) like [JSF](http://www.oracle.com/technetwork/java/javaee/javaserverfaces-139869.html) and [CDI](http://www.cdi-spec.org/) annotations support and [Spring Security](http://projects.spring.io/spring-security/) JSF Facelet Tag support.
[jsf-spring-boot-autoconfigures](../tree/master/jsf-spring-boot-autoconfigures)	| Group of all Auto Configure modules.
[jsf-spring-boot-starters](../tree/master/jsf-spring-boot-starters)	| Group of all Starter modules.

See what's inside jsf-spring-boot-autoconfigures module:

module | Description
------------ | -------------
[jsf-spring-boot-autoconfigure](../tree/master/jsf-spring-boot-autoconfigures/jsf-spring-boot-autoconfigure)	| Jsf Spring Boot Autoconfiguration for JavaxFaces.
[jsf-mojarra-spring-boot-autoconfigure](../tree/master/jsf-spring-boot-autoconfigures/jsf-mojarra-spring-boot-autoconfigure)	| Jsf Spring Boot Autoconfiguration for [Mojarra](https://javaserverfaces.java.net/).
[jsf-myfaces-spring-boot-autoconfigure](../tree/master/jsf-spring-boot-autoconfigures/jsf-myfaces-spring-boot-autoconfigure)	| Jsf Spring Boot AutoConfiguration for [MyFaces](http://myfaces.apache.org/).
[jsf-omnifaces-spring-boot-autoconfigure](../tree/master/jsf-spring-boot-autoconfigures/jsf-omnifaces-spring-boot-autoconfigure)	| Jsf Spring Boot Autoconfiguration for [OmniFaces](http://omnifaces.org/).
[jsf-primefaces-spring-boot-autoconfigure](../tree/master/jsf-spring-boot-autoconfigures/jsf-primefaces-spring-boot-autoconfigure)	| Jsf Spring Boot Autoconfiguration for  [PrimeFaces](http://primefaces.org/).
[jsf-bootsfaces-spring-boot-autoconfigure](../tree/master/jsf-spring-boot-autoconfigures/jsf-bootsfaces-spring-boot-autoconfigure)	| Jsf Spring Boot Autoconfiguration for  [BootsFaces](http://bootsfaces.net/).
[jsf-butterfaces-spring-boot-autoconfigure](../tree/master//jsf-spring-boot-autoconfiguresjsf-butterfaces-spring-boot-autoconfigure)	| Jsf Spring Boot Autoconfiguration for  [ButterFaces](http://butterfaces.net/).
[jsf-angularfaces-spring-boot-autoconfigure](../tree/master/jsf-spring-boot-autoconfigures/jsf-angularfaces-spring-boot-autoconfigure)	| Jsf Spring Boot Autoconfiguration for  [AngularFaces](http://angularfaces.net/).
[jsf-jetty-spring-boot-autoconfigure](../tree/master/jsf-spring-boot-autoconfigures/jsf-jetty-spring-boot-autoconfigure)	| Jsf Spring Boot AutoConfiguration for [Jetty](http://www.eclipse.org/jetty).
[jsf-jetty-myfaces-spring-boot-autoconfigure](../tree/master/jsf-spring-boot-autoconfigures/jsf-jetty-myfaces-spring-boot-autoconfigure)	| Jsf Spring Boot AutoConfiguration for [Jetty](http://www.eclipse.org/jetty) and [MyFaces](http://myfaces.apache.org/).
[jsf-undertow-spring-boot-autoconfigure](../tree/master/jsf-spring-boot-autoconfigures/jsf-undertow-spring-boot-autoconfigure) | Jsf Spring Boot AutoConfiguration for [Undertow](http://undertow.io).
[jsf-undertow-myfaces-spring-boot-autoconfigure](../tree/master/jsf-spring-boot-autoconfigures/jsf-undertow-myfaces-spring-boot-autoconfigure) | Jsf Spring Boot AutoConfiguration for [Undertow](http://undertow.io) and [MyFaces](http://myfaces.apache.org/).

See what's inside jsf-spring-boot-starters module:

module | Description
------------ | -------------
[jsf-spring-boot-starter](../tree/master/jsf-spring-boot-starters/jsf-spring-boot-starter)	| Jsf Spring Boot Starter for [Tomcat](http://tomcat.apache.org/) and [Mojarra](https://javaserverfaces.java.net/) and [PrimeFaces](http://primefaces.org).
[jsf-bootsfaces-spring-boot-starter](../tree/master/jsf-spring-boot-starters/jsf-bootsfaces-spring-boot-starter)	| Jsf Spring Boot Starter for [Tomcat](http://tomcat.apache.org/) and [Mojarra](https://javaserverfaces.java.net/) and [BootsFaces](http://bootsfaces.net) and [AngularFaces](http://angularfaces.net) and [PrimeFaces](http://primefaces.org).
[jsf-butterfaces-spring-boot-starter](../tree/master/jsf-spring-boot-starters/jsf-butterfaces-spring-boot-starter)	| Jsf Spring Boot Starter for [Tomcat](http://tomcat.apache.org/) and [Mojarra](https://javaserverfaces.java.net/) and [ButterFaces](http://butterfaces.org) and [BootsFaces](http://bootsfaces.net) and [PrimeFaces](http://primefaces.org).
[jsf-myfaces-spring-boot-starter](../tree/master/jsf-spring-boot-starters/jsf-myfaces-spring-boot-starter)	| Jsf Spring Boot Starter for [Tomcat](http://tomcat.apache.org/) and [MyFaces](http://myfaces.apache.org/) and [PrimeFaces](http://primefaces.org).
[jsf-myfaces-bootsfaces-spring-boot-starter](../tree/master/jsf-spring-boot-starters/jsf-myfaces-bootsfaces-spring-boot-starter)	| Jsf Spring Boot Starter for [Tomcat](http://tomcat.apache.org/) and [MyFaces](http://myfaces.apache.org/) and [BootsFaces](http://bootsfaces.net) and [AngularFaces](http://angularfaces.net) and [PrimeFaces](http://primefaces.org).
[jsf-myfaces-butterfaces-spring-boot-starter](../tree/master/jsf-spring-boot-starters/jsf-myfaces-butterfaces-spring-boot-starter)	| Jsf Spring Boot Starter for [Tomcat](http://tomcat.apache.org/) and [MyFaces](http://myfaces.apache.org/) and [ButterFaces](http://butterfaces.org) and [BootsFaces](http://bootsfaces.net) and [PrimeFaces](http://primefaces.org).
[jsf-jetty-spring-boot-starter](../tree/master/jsf-spring-boot-starters/jsf-jetty-spring-boot-starter)	| Jsf Spring Boot Starter for [Jetty](http://www.eclipse.org/jetty) and [Mojarra](https://javaserverfaces.java.net/) and [PrimeFaces](http://primefaces.org).
[jsf-jetty-bootsfaces-spring-boot-starter](../tree/master/jsf-spring-boot-starters/jsf-jetty-bootsfaces-spring-boot-starter)	| Jsf Spring Boot Starter for [Jetty](http://www.eclipse.org/jetty) and [Mojarra](https://javaserverfaces.java.net/) and [BootsFaces](http://bootsfaces.net) and [AngularFaces](http://angularfaces.net) and [PrimeFaces](http://primefaces.org).
[jsf-jetty-butterfaces-spring-boot-starter](../tree/master/jsf-spring-boot-starters/jsf-jetty-butterfaces-spring-boot-starter)	| Jsf Spring Boot Starter for [Jetty](http://www.eclipse.org/jetty) and [Mojarra](https://javaserverfaces.java.net/) and [ButterFaces](http://butterfaces.org) and [BootsFaces](http://bootsfaces.net) and [PrimeFaces](http://primefaces.org).
[jsf-jetty-myfaces-spring-boot-starter](../tree/master/jsf-spring-boot-starters/jsf-jetty-myfaces-spring-boot-starter)	| Jsf Spring Boot Starter for [Jetty](http://www.eclipse.org/jetty) and [MyFaces](http://myfaces.apache.org/) and [PrimeFaces](http://primefaces.org).
[jsf-jetty-myfaces-bootsfaces-spring-boot-starter](../tree/master/jsf-spring-boot-starters/jsf-jetty-myfaces-bootsfaces-spring-boot-starter)	| Jsf Spring Boot Starter for [Jetty](http://www.eclipse.org/jetty) and [MyFaces](http://myfaces.apache.org/) and [BootsFaces](http://bootsfaces.net) and [AngularFaces](http://angularfaces.net) and [PrimeFaces](http://primefaces.org).
[jsf-jetty-myfaces-butterfaces-spring-boot-starter](../tree/master/jsf-spring-boot-starters/jsf-jetty-myfaces-butterfaces-spring-boot-starter)	| Jsf Spring Boot Starter for [Jetty](http://www.eclipse.org/jetty) and [MyFaces](http://myfaces.apache.org/) and [ButterFaces](http://butterfaces.org) and [BootsFaces](http://bootsfaces.net) and [PrimeFaces](http://primefaces.org).
[jsf-undertow-spring-boot-starter](../tree/master/jsf-spring-boot-starters/jsf-undertow-spring-boot-starter) | Jsf Spring Boot Starter for [Undertow](http://undertow.io) and [Mojarra](https://javaserverfaces.java.net/) and [PrimeFaces](http://primefaces.org).
[jsf-undertow-bootsfaces-spring-boot-starter](../tree/master/jsf-spring-boot-starters/jsf-undertow-bootsfaces-spring-boot-starter) | Jsf Spring Boot Starter for [Undertow](http://undertow.io) and [Mojarra](https://javaserverfaces.java.net/) and [BootsFaces](http://bootsfaces.net) and [AngularFaces](http://angularfaces.net) and [PrimeFaces](http://primefaces.org).
[jsf-undertow-butterfaces-spring-boot-starter](../tree/master/jsf-spring-boot-starters/jsf-undertow-butterfaces-spring-boot-starter) | Jsf Spring Boot Starter for [Undertow](http://undertow.io) and [Mojarra](https://javaserverfaces.java.net/) and [ButterFaces](http://butterfaces.org) and [BootsFaces](http://bootsfaces.net) and [PrimeFaces](http://primefaces.org).
[jsf-undertow-myfaces-spring-boot-starter](../tree/master/jsf-spring-boot-starters/jsf-undertow-myfaces-spring-boot-starter) | Jsf Spring Boot Starter for [Undertow](http://undertow.io) and [MyFaces](http://myfaces.apache.org/) and [PrimeFaces](http://primefaces.org).
[jsf-undertow-myfaces-bootsfaces-spring-boot-starter](../tree/master/jsf-spring-boot-starters/jsf-undertow-myfaces-bootsfaces-spring-boot-starter) | Jsf Spring Boot Starter for [Undertow](http://undertow.io) and [MyFaces](http://myfaces.apache.org/) and [BootsFaces](http://bootsfaces.net) and [AngularFaces](http://angularfaces.net) and [PrimeFaces](http://primefaces.org).
[jsf-undertow-myfaces-butterfaces-spring-boot-starter](../tree/master/jsf-spring-boot-starters/jsf-undertow-myfaces-butterfaces-spring-boot-starter) | Jsf Spring Boot Starter for [Undertow](http://undertow.io) and [MyFaces](http://myfaces.apache.org/) and [ButterFaces](http://butterfaces.org) and [BootsFaces](http://bootsfaces.net) and [PrimeFaces](http://primefaces.org).

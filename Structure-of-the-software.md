
This software is multi-module [Maven](http://maven.apache.org) project and follows [Spring Boot Reference](http://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-developing-auto-configuration.html) to create JSF Auto Configuration.

See what's inside root module:

module | Description
------------ | -------------
[joinfaces-dependencies](../tree/master/joinfaces-dependencies)	| Defines properties, dependencyManagement and pluginManagement.
[joinfaces-parent](../tree/master/joinfaces-parent)	| Parent Project of all modules except joinfaces-dependencies. Defines: [Jacoco](http://www.eclemma.org/jacoco/) test coverage, integration tests with [Failsafe](http://maven.apache.org/surefire/maven-failsafe-plugin/), enforce required maven release, profiles to quality checks with [Duplicate Finder](https://github.com/basepom/duplicate-finder-maven-plugin), [Checkstyle](http://checkstyle.sourceforge.net/), [PMD](https://pmd.github.io/), [CPD](https://pmd.github.io/), [Cycles](https://github.com/andrena/no-package-cycles-enforcer-rule), [FindBugs](http://findbugs.sourceforge.net/).
[joinfaces-test](../tree/master/joinfaces-test)	| Utility JSF Mock classes library.
[joinfaces-autoconfigure](../tree/master/joinfaces-autoconfigure)	| JoinFaces Autoconfiguration for JavaxFaces, [Mojarra](https://javaserverfaces.java.net/), [MyFaces](http://myfaces.apache.org/), [OmniFaces](http://omnifaces.org/), [Weld](http://weld.cdi-spec.org/), [PrimeFaces](http://primefaces.org/), [BootsFaces](http://bootsfaces.net/), [ButterFaces](http://butterfaces.net/), [AngularFaces](http://angularfaces.net/), [Tomcat](http://tomcat.apache.org), [Jetty](http://www.eclipse.org/jetty) and [Undertow](http://undertow.io). Integration solution for [JSF](http://www.oracle.com/technetwork/java/javaee/javaserverfaces-139869.html) and [Spring Boot](http://projects.spring.io/spring-boot/) and [CDI](http://www.cdi-spec.org/) annotations.
[joinfaces-starters](../tree/master/joinfaces-starters)	| Group of all JoinFaces Starter modules listed below.
[spring-security-jsf-taglib](../tree/master/spring-security-jsf-taglib)	| [Spring Security](http://projects.spring.io/spring-security/) JSF Facelet Tag support.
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

Utility Starters | Description
------------ | -------------
[omnifaces1-spring-boot-starter](../tree/master/joinfaces-starters/omnifaces1-spring-boot-starter)	| Joinfaces Starter for [OmniFaces 1.x](http://omnifaces.org/).
[omnifaces3-spring-boot-starter](../tree/master/joinfaces-starters/omnifaces3-spring-boot-starter)	| Joinfaces Starter for [OmniFaces 3.x](http://omnifaces.org/). Pulls [Weld](http://weld.cdi-spec.org) starter.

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

Extra Starters (pulls rewrite-spring-boot-starter) | Description
------------ | -------------
[rewrite-spring-boot-starter](../tree/master/joinfaces-starters/rewrite-spring-boot-starter)	| Joinfaces Starter for [Ocpsoft Rewrite](https://www.ocpsoft.org/rewrite/).
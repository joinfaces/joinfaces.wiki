All JSF libraries supported by JoinFaces could be configured via application.yml or application.properties.

Table below explain jsf namespace. Note link of full example configuration.

Library | Namespace | Example 
------------ | ------------- | --------- 
standard (javax.faces) | jsf | jsf.PROJECT_STAGE: Development
[primefaces](http://primefaces.org/) | jsf.primefaces | jsf.primefaces.theme: overcast
[bootsfaces](http://bootsfaces.net/) | jsf.bootsfaces | jsf.bootsfaces.USETHEME: true
[butterfaces](http://butterfaces.org/) | jsf.butterfaces | jsf.butterfaces.provideJQuery: true
[adminfaces](https://adminfaces.github.io/site/) | jsf.adminfaces | jsf.adminfaces.skin: skin-blue
[icefaces](http://www.icesoft.org/java/projects/ICEfaces/overview.jsf) | jsf.icefaces | jsf.icefaces.compressDom: true
[richfaces](https://github.com/richfaces/richfaces) | jsf.richfaces | jsf.richfaces.resourceDefaultTTL: 86400
[omnifaces](http://omnifaces.org/) | jsf.omnifaces | jsf.omnifaces.FACES_VIEWS_ENABLED: true
[angularfaces](http://angularfaces.net/) | jsf.angularfaces | jsf.angularfaces.addLabels: true
[mojarra](https://javaserverfaces.java.net/) | jsf.mojarra | jsf.mojarra.preferXHTML: true
[myfaces](http://myfaces.apache.org/) | jsf.myfaces | jsf.myfaces.PRETTY_HTML: true
[jetty](http://www.eclipse.org/jetty) | jsf.jetty | jsf.jetty.classPathResource: META-INF/resources
[undertow](http://undertow.io) | jsf.undertow | jsf.undertow.classPathResource: META-INF/resources

Look full [application.yml](https://github.com/joinfaces/joinfaces/blob/master/joinfaces-autoconfigure/src/test/resources/application-propertyTest.yml) example.

Additional information in [#22](https://github.com/joinfaces/joinfaces/issues/22)

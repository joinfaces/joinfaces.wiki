## Some places you have to observe:
  - **Library** homepage
  - **Library** source code

## 1. Change jsf-spring-boot-starter-parent pom.xml 
- Include **dependencyManagement** of the library.
- Use **property to define library version**. 
- Use the **lastest stable** version of the library.
- It should ideally be deployed at maven central.

## 2. Add library package at jsf-spring-boot-autoconfigure module
- Mark all of dependencies of the library as **provided** at pom.xml.
- Create **Library**Properties and **Library**ServletContextConfigurer classes. Create library namespace from context-param of the library.
- Create **Library**ServletContextInitializer class. Verify if there is faces-context.xml with another name inside the library. Check META-INF/services/ServletContainerInitializer inside library.jar to see if any ServletContainerInitializer should be initialized.
- Create **Library**SpringBootAutoconfiguration. It should instantiate **Library**ServletContextInitializer and activate **Library**Properties.
- Create META-INF/spring.factories to spring boot initialize **Library**SpringBootAutoconfiguration
- If necessary, create faces-config.xml to add some jsf configuration.
- Tests should be included.
- Follow JoinFaces checkstyle.
- See [BootsFaces Autoconfigure](https://github.com/joinfaces/joinfaces/tree/master/jsf-spring-boot-autoconfigure/src/main/java/org/joinfaces/bootsfaces) as good library example. Of course, don't forget [test](https://github.com/joinfaces/joinfaces/tree/master/jsf-spring-boot-autoconfigure/src/test/java/org/joinfaces/bootsfaces).

## 3. Create six jsf library spring boot starters

- Add all of six jsf library spring boot starters to **modules** section of jsf-spring-boot-starters/pom.xml
- Create pom.xml adding all of requeried dependencies to use the library, including servlet container (tomcat jetty or undertow), jsf implementation (mojarra or myfaces) and other libraries.
- Include empty class to force javadoc generation.
- Test compatibility with default libraries [OmniFaces](http://omnifaces.org) and [PrimeFaces](http://primefaces.org).
- See [BootsFaces Starter](https://github.com/joinfaces/joinfaces/tree/master/jsf-spring-boot-starters/jsf-bootsfaces-spring-boot-starter) as good library example.

## 4. Create example using the new starter and library components
- Fork [joinfaces-example](https://github.com/joinfaces/joinfaces-example) if you prefer.
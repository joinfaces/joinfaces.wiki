Joinfaces' applications can be deployed to existing Servlet Containers when used with `war`-packaging.

At first, read the relevant sections in the _Spring Boot_ reference guide:

- [88.1 Create a Deployable War File](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#howto-create-a-deployable-war-file)
- [88.3 Deploying a WAR to WebLogic](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#howto-weblogic)

# Servlet-only containers

Deploying a Joinfaces' based application to an servlet-only container like Apache Tomcat, which is common use case. You just have to mark the corresponding starter as provided. We provide two example projects for this:

- https://github.com/joinfaces/joinfaces-gradle-war-example
- https://github.com/joinfaces/joinfaces-maven-war-example

A more detailed discussion about this topic can be found here: https://github.com/joinfaces/joinfaces/issues/77

# Full Java-EE containers

Building a Joinfaces application which can be deployed to a full Java-EE container like Glassfish or WildFly requires a more complex dependency setup. Not only the apis and implementations for Servlet and JSP are provided by these containers, but also for JSTL, CDI and JSF itself. Therefore many dependencies must be marked as provided.

More information and an example configuration for this can be found here:

- https://github.com/joinfaces/joinfaces/issues/475#issuecomment-388591075
- https://github.com/joinfaces/joinfaces/issues/475#issuecomment-389685545
Starting with JoinFaces 4.0, the User Guide and Javadocs are published to [docs.joinfaces.org/current](https://docs.joinfaces.org/current)

# Breaking Changes
## Properties

The property prefixes have changed with JoinFaces 4.0. All properties are now prefixed with `joinfaces.`
The complete list of properties can be found [here](https://docs.joinfaces.org/current/reference/#properties).

## Starter dependencies

`jsf-spring-boot-starter` doesn't pull OmniFaces anymore. If you want to continue using OmniFaces, you have to declare an explicit dependency on `omnfaces1-spring-boot-starter`.

`org.joinfaces:spring-security-jsf-taglib` library was renamed to `org.joinfaces:joinfaces-security-taglib`. `jsf-spring-boot-starter` doesn't pull `org.joinfaces:spring-security-jsf-taglib` anymore. If you want to continue using it, you have to declare an explicit dependency on `security-spring-boot-starter`.

# New features

## Classpath scanning at build time

The support for embedded servlet containers requries JoinFaces to perform a full classpath scan.
Starting with JoinFaces 4.0, we provide plugins for [Maven](https://maven.apache.org/) and [Gradle](https://gradle.org/) to perform this scan at build time in order to improve the application startup time.
More information about this can be found [here](https://docs.joinfaces.org/current/reference/#_build_tools_integration)
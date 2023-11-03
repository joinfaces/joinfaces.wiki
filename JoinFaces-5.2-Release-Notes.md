## AOT Changes

The Maven- and Gradle-Plugins provided by JoinFaces have been removed. The build-time classpath scanning is now integrated into Spring Boots's AOT support.

## Dependency Management

The dependency management lists provided by JoinFaces have been restructured.
To keep the old behavior of the `joinfaces-dependencies` BOM, you can switch to `joinfaces-plaform`.
### Description

This project reuses the beans and configurations set up in the [micro-deps-spring-config](https://github.com/4finance/micro-deps-spring-config) project. Please check the documentation of that project to receive more in depth information about its content.

To put it briefly we are setting up via `@EnableServiceDiscovery`. This annotation imports  __ServiceDiscoveryConfiguration__ that imports __ServiceResolverConfiguration__ configurations and beans that provide (names in brackets are names of classes)

- Microservice's host and port (__MicroserviceAddressProvider__)
- Zookeeper connection client (__CuratorFramework__)
- Registration of the microservice in Zookeeper (__ServiceInstance__)
- Service discovery (__ServiceDiscovery__)
- Dependency watching - checking if dependency is still alive (__DependencyWatcher__)
- Parsing of microservice configuration - defaults to classpath resource _microservice.json_ (__ServiceConfigurationResolver__)
- Service resolution (__ServiceResolver__)

### Module configuration

If you want to use only this module just add a dependency:

```groovy
repositories {
    jcenter()
}

dependencies {
    compile 'com.ofg:micro-infra-spring-base:0.5.5-SNAPSHOT'
}
```

and the you have to enable service discovery via annotation:

```java
@Configuration
@EnableServiceDiscovery
class MyWebAppConfiguration {
}
```


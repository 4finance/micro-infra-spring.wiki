### Description

Configures JSON serialization for objects returned by controllers' methods.

### Module configuration

If you want to setup only this module just add a dependency:

```groovy
repositories {
    jcenter()
}

dependencies {
    compile 'com.ofg:micro-infra-spring-base:0.5.5-SNAPSHOT'
}
```

and enable this feature via annotation:

```java
@Configuration
@EnableJSONViewResolver
class MyWebAppConfiguration {

}
```

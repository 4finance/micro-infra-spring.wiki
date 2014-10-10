### Description

Configures JSON serialization for objects returned by controllers' methods.

### Module configuration

If you want to setup only this module just add a dependency:

```
repositories {
    jcenter()
}

dependencies {
    compile 'com.ofg:micro-infra-spring-base:0.4.1'
}
```

and either

component scan over __com.ofg.infrastructure.web.view__:

```
@Configuration
@ComponentScan("com.ofg.infrastructure.web.view")
class MyWebAppConfiguration {
}
```

or add the configuration explicitly

```
@Configuration
@Import(com.ofg.infrastructure.web.view.ViewConfiguration)
class MyModuleConfiguration {
}
```
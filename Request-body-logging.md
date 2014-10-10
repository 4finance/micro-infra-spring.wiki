### Description

This module is responsible for logging request body in debug mode. It registers a __Log4jNestedDiagnosticContextFilter__ extension called __RequestBodyLoggingContextFilter__. 

### Example of usage

You can provide max payload that should be printed in logs by providing a property like presented below (example for a payload of 1000 chars).

```
request.payload.logging.maxlength:1000
```

### Module configuration

If you want to use only this module just add a dependency:

```
repositories {
    jcenter()
}

dependencies {
    compile 'com.ofg:micro-infra-spring-base:0.4.1'
}
```

and either

component scan over __com.ofg.infrastructure.web.filter.logging__:

```
@Configuration
@ComponentScan("com.ofg.infrastructure.web.filter")
class MyWebAppConfiguration {
}
```

or add the configuration explicitly

```
@Configuration
@Import(com.ofg.infrastructure.web.filter.logging.RequestFilterConfiguration)
class MyModuleConfiguration {
}
```

also you have to explicitly provide __DEBUG__ logging level for this component.

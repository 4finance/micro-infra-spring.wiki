## How to use all of the core parts of the system?

### With Swagger

If you want to profit from the whole core stack presented above just add a dependency:

```
repositories {
    jcenter()
}

dependencies {
    compile 'com.ofg:micro-infra-spring:0.5.5-SNAPSHOT'
}
```

and enable microservice stack with swagger api documentation.

```
@Configuration
@EnableMicroserviceStack
@EnableSwaggerDocumentation
class MyWebAppConfiguration {
}
```

### Without Swagger

If you don't want to add Swagger and still want to have the whole base functionality just add a enable microservice stack without swagger:

```
repositories {
    jcenter()
}

dependencies {
    compile 'com.ofg:micro-infra-spring-base:0.5.5-SNAPSHOT'
}
```

and

```
@Configuration
@EnableMicroserviceStack
class MyWebAppConfiguration {
}
```

##How to use only parts of it?

If you want to just profit only from the selected modules (if that's actually possible) by enabling specific feature.

```
@Configuration
@EnableMetrics
class FooConfiguration {
}
```

```
@Configuration
@EnableHealthCheck
@EnableControllerException
class FooConfiguration {
}
```
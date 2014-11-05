## How to use all of the core parts of the system?

### With Swagger

If you want to profit from the whole core stack presented above just add a dependency:

```
repositories {
    jcenter()
}

dependencies {
    compile 'com.ofg:micro-infra-spring:0.4.1'
}
```

and either

component scan over __com.ofg.infrastructure__:

```
@Configuration
@ComponentScan("com.ofg.infrastructure")
class MyWebAppConfiguration {
}
```

or add the configuration explicitly

```
@Configuration
@Import(com.ofg.infrastructure.config.WebAppConfiguration)
class MyWebAppConfiguration {
}
```

### Without Swagger

If you don't want to add Swagger and still want to have the whole base functionality just add a dependency:

```
repositories {
    jcenter()
}

dependencies {
    compile 'com.ofg:micro-infra-spring-base:0.4.1'
}
```

and either

component scan over __com.ofg.infrastructure__:

```
@Configuration
@ComponentScan("com.ofg.infrastructure")
class MyWebAppConfiguration {
}
```

or add the configuration explicitly

```
@Configuration
@Import(com.ofg.infrastructure.config.BaseWebAppConfiguration)
class MyWebAppConfiguration {
}
```

##How to use only parts of it?

If you want to just profit only from the selected modules (if that's actually possible) either

component scan over __com.ofg.infrastructure.(selected_module)__:

```
@Configuration
@ComponentScan("com.ofg.infrastructure.metrics")
class MyWebAppConfiguration {
}
```

or add the configuration explicitly

```
@Configuration
@Import(com.ofg.infrastructure.metrics.registry.MetricsRegistryConfiguration)
class MyMetricsRegistryConfiguration {
}
```


-----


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

If you want to just profit only from the selected modules (if that's actually possible) either

component scan over __com.ofg.infrastructure.(selected_module)__:

```
@Configuration
@ComponentScan("com.ofg.infrastructure.metrics")
class MyWebAppConfiguration {
}
```

or add the configuration explicitly

```
@Configuration
@Import(com.ofg.infrastructure.metrics.registry.MetricsRegistryConfiguration)
class MyMetricsRegistryConfiguration {
}
```
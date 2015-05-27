## Quick start

Just clone [`boot-microservice`](https://github.com/4finance/boot-microservice) sample project and look around.

## How to use it with Spring Boot?

If you want to profit from the whole core stack presented above just add a dependency:

```groovy
repositories {
    jcenter()
}

dependencies {
    compile 'com.ofg:micro-infra-spring-boot-starter:0.8.20'
}
```
and enable it:

```groovy
@SpringBootApplication
class YourMainClass {
}
```

## How to use all of the core parts of the system?

### With Swagger

If you want to profit from the whole core stack presented above just add a dependency:

```groovy
repositories {
    jcenter()
}

dependencies {
    compile 'com.ofg:micro-infra-spring:0.6.0'
}
```
and enable microservice stack with swagger api documentation.

```groovy
@Configuration
@ComponentScan
@EnableMicroservice              // microservice
@EnableMicroserviceDocumentation // swagger api documentation
class MyWebAppConfiguration {
}
```

In [Spring Boot](http://projects.spring.io/spring-boot/) projects __micro-infra-spring__ will work out of the box without any configuration needed.

```groovy
@Configuration
@ComponentScan
@EnableAutoConfiguration       // spring boot autoconfiguration
class MyWebAppConfiguration {
}
```


### Without Swagger

If you don't want to add Swagger and still want to have the whole base functionality just add a enable microservice stack without swagger:

```groovy
repositories {
    jcenter()
}

dependencies {
    compile 'com.ofg:micro-infra-spring-base:0.6.0'
}
```

and 

```groovy
@Configuration
@EnableMicroservice
class MyWebAppConfiguration {
}
```

Second step is required only if you are not using [Spring Boot](http://projects.spring.io/spring-boot/). 

Swagger is enabled automatically when annotation `com.wordnik.swagger.annotations.Api` is used. To disable this feature use VM argument:

    -Dcom.ofg.infra.microservice.documentation.auto=false

##How to use only parts of it?

If you want to just profit only from the selected modules (if that's actually possible) by enabling specific feature.

```groovy
@Configuration
@EnableMetrics
class FooConfiguration {
}
```

```groovy
@Configuration
@EnableHealthCheck
@EnableExceptionHandler
class FooConfiguration {
}
```

On [Spring Boot](http://projects.spring.io/spring-boot/) application you need to disable autoconfiguration first:

    -Dcom.ofg.infra.microservice.documentation.auto=false
    -Dcom.ofg.infra.microservice.auto=false
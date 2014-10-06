#### Swagger modules (micro-infra-spring-swagger / micro-infra-spring-swagger-ui)

- [Swagger - API documentation](#swagger---api-documentation) - module __micro-infra-spring-swagger__ 
- [Swagger UI](#swagger---api-documentation) - module __micro-infra-spring-swagger-ui__


***


## Swagger - API documentation

### Description

Imagine that you are entering to a new project and would like to check how does the outside world communicate with your Spring application. How would you do it? How would you test your application? You can search your code for @Controller annotated methods but we don't like to do lame stuff - we are too cool to do that.

That's why we use [Swagger](https://github.com/wordnik/swagger-spec). And you should too - check out their [live demo](http://petstore.swagger.wordnik.com/). It's documenting your API automatically but you can provide more annotations to describe your API even more beautifully.

#### Backend API documentation

Swagger consists of two separate parts - __documenting API (backend)__ and __presentation of the API (swagger-ui)__. The configuration presented below shows you how to add the __backend API documentation__.

### Example of usage

Below you can find an example of some of Swagger's annotations in action.

```
package com.ofg.infrastructure.healthcheck

import com.wordnik.swagger.annotations.Api
import com.wordnik.swagger.annotations.ApiOperation
import groovy.transform.CompileStatic
import groovy.transform.PackageScope
import org.springframework.http.MediaType
import org.springframework.web.bind.annotation.RequestMapping
import org.springframework.web.bind.annotation.RequestMethod
import org.springframework.web.bind.annotation.RestController

/**
 * {@link RestController} that responds with OK when server is alive
 */
@RestController
@CompileStatic
@PackageScope
@Api(value = "ping", description = "PING API")
class PingController {

    @RequestMapping(value = "/ping", method = RequestMethod.GET, produces = MediaType.TEXT_PLAIN_VALUE)
    @ApiOperation(value = "Ping server", notes = "Returns OK if server is alive")
    String ping() {
        return "OK"
    }
}

```

### Module configuration

If you want to use only this module just add a dependency:

```
repositories {
    jcenter()
}

dependencies {
    compile 'com.ofg:micro-infra-spring-swagger:0.4.1'
}
```

and either

component scan over __com.ofg.infrastructure.metrics.publishing__:

```
@Configuration
@ComponentScan("com.ofg.infrastructure.web.swagger")
class MyWebAppConfiguration {
}
```

or add the configuration explicitly

```
@Configuration
@Import(com.ofg.infrastructure.web.swagger.SwaggerConfiguration)
class MyModuleConfiguration {
}
```

## Swagger UI

### Description

If you are too lazy to add the swagger-ui resources manually - don't worry, we've already done that for you. Just add this module  

#### Backend API documentation

Swagger UI resources are placed in __/resources/static/swagger__ folder. That means that you will have it (for Spring Boot) out of the box when you access the http://yourmicroservice.com/swagger/ URL.

#### Overriding default Swagger-UI

When using Swagger-UI you have to provide the URL to which you want to call from your front-end to retrieve the API docs. Until now (05/09/2014) the value where the docs are searched for is fixed. So either you have to provide it yourself manually or you can create a resource that will be picked up by your resource resolvers (for Spring Boot for example in __/resources/static__ folder)

```
swagger/swagger-config.js
```

there you can provide custom config for Swagger - for example:

```
window.authorizations.add("key", new ApiKeyAuthorization("someHeaderKey", "someHeaderValue", "header"));
```

### Module configuration

If you want to use only this module just add a dependency:

```
repositories {
    jcenter()
}

dependencies {
    compile 'com.ofg:micro-infra-spring-swagger-ui:0.4.1'
}
```
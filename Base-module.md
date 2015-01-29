## Parts of base module (micro-infra-spring-base)

- [Service discovery](#service-discovery)
- [Spring environment setup](#spring-environment-setup)
- [Health check](#health-check)
- [Metrics publishing](#metrics-publishing)
- [Controller exceptions handling](#controller-exceptions-handling)
- [JSON View resolving](#json-view-resolving)
- [CorrelationId setting](#correlationid-setting)
- [Request body logging](#request-body-logging)
- [Customized rest template](#customized-rest-template)
- [Abstraction over RestTemplate - bound with service discovery](#abstraction-over-resttemplate---bound-with-service-discovery)


***


## Service discovery

### Description

This project reuses the beans and configurations set up in the [micro-deps-spring-config](https://github.com/4finance/micro-infra-spring/blob/master/micro-deps/README.md) project. Please check the documentation of that project to receive more in depth information about its content.

To put it briefly we are setting up via __ServiceDiscoveryConfiguration__ that imports __ServiceResolverConfiguration__ configurations and beans that provide (names in brackets are names of classes)

- Microservice's host and port (__MicroserviceAddressProvider__)
- Zookeeper connection client (__CuratorFramework__)
- Registration of the microservice in Zookeeper (__ServiceInstance__)
- Service discovery (__ServiceDiscovery__)
- Dependency watching - checking if dependency is still alive (__DependencyWatcher__)
- Parsing of microservice configuration - defaults to classpath resource _microservice.json_ (__ServiceConfigurationResolver__)
- Service resolution (__ServiceResolver__)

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

and the you have to either:

component scan over __com.ofg.infrastructure.discovery__:

```
@Configuration
@ComponentScan("com.ofg.infrastructure.discovery")
class MyWebAppConfiguration {
}
```

or add the configuration explicitly

```
@Configuration
@Import(com.ofg.infrastructure.discovery.ServiceDiscoveryConfiguration)
class MyModuleConfiguration {
}
```

## Spring Environment setup

### Description

__EnvironmentSetupVerifier__ is a Spring's _ApplicationListener_ that verifies that you have provided a spring profile upon application execution (via __spring.profiles.active__ system property). If it's not provided the application will close with error.


### Example of usage

Example setup for Groovy (note that you don't have to register __EnvironmentSetupVerifier__ as a bean):

```
@TypeChecked
@Configuration
@EnableAutoConfiguration
@EnableAspectJAutoProxy(proxyTargetClass = true)
@ComponentScan(basePackages = ["com.ofg.microservice", "com.ofg.twitter", "com.mangofactory.swagger"])
@EnableCaching
@EnableAsync
class Application {

    static void main(String[] args) {
        SpringApplication application = new SpringApplication(Application)
        application.addListeners(new EnvironmentSetupVerifier(Profiles.all()))
        application.run(args)
    }
}
```

where __Profiles__ looks like this:

```
@TypeChecked
class Profiles {
    public static final String PRODUCTION = "prod"
    public static final String TEST = "test"
    public static final String DEVELOPMENT = "dev"

    static List<String> all() {
        return [PRODUCTION, TEST, DEVELOPMENT]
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
    compile 'com.ofg:micro-infra-spring-base:0.4.1'
}
```

## Health check

### Description

It's nice to know that your application is up and running, isn't it? We monitor our microservices via Zabbix that pings to our controllers. If you want to you can do the same by picking this module.

In __HealthCheckConfiguration__ we are registering a __PingController__ that if you send a __GET__ request to __/ping__ it will respond with __OK__ if it's alive.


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

component scan over __com.ofg.infrastructure.healthcheck__:

```
@Configuration
@ComponentScan("com.ofg.infrastructure.healthcheck")
class MyWebAppConfiguration {
}
```

or add the configuration explicitly

```
@Configuration
@Import(com.ofg.infrastructure.healthcheck.HealthCheckConfiguration)
class MyModuleConfiguration {
}
```

## Metrics publishing

### Description

We have microservices so we need to monitor our system. Not only whether they are alive or not. We want to measure as much as possible. From every possible angle - amount of requests, technical stuff like how many errors we have or from business perspective - how many loans are issued per minute (or whatever). We collect those measurements in [Graphite](http://graphite.wikidot.com).

If you select this module we will give you two publishers (Graphite - __GraphitePublisher__ and JMX - __JmxPublisher__) that will provide setup for your metrics to be published in Graphite and as an MBean.

As a Spring bean we are providing beans (including __MetricRegistry__ that is required by all metrics) that will take care of the metric name standards that we have in 4finance:

```
 (root-name).(environment).(country).(application-name).(metric-name)
```

### Example of usage


Sample metric gathering class (extract from [Boot microservice template](https://github.com/4finance/boot-microservice/)):

```
class MatchProbabilityMetrics {

    private final Map<PlaceResolutionProbability, Meter> probabilityMeters = [:]

    MatchProbabilityMetrics(MetricRegistry metricRegistry) {
        registerProbabilityMetrics(metricRegistry)
    }

    void update(PlaceResolutionProbability probability) {
        probabilityMeters[probability].mark()
    }

    private void registerProbabilityMetrics(MetricRegistry metricRegistry) {
        PlaceResolutionProbability.values().each { probability ->
            probabilityMeters[probability] = metricRegistry.meter("twitter.places.analyzed.probability.$probability")
        }
    }
}
```

Example of a metric path (for different measurements of high probability of locations of tweets)

```
apps.test.pl.twitter-places-analyzer.places.analyzed.probability.high
```

### Metrics properties 

Below you can find properties with its default values:
 
```
# Host where Graphite is deployed
graphite.host=graphite.4finance.net

# Port for Graphite
graphite.port=2003

# Publishing interval in ms 
graphite.publishing.interval=15000

# Root metrics param of 'apps'
metrics.path.root=apps

# Environment to which you deploy application ('test', 'stage', 'prod')
metrics.path.environment=test

# Country for which you deploy your app
metrics.path.country=pl

# Your app name
metrics.path.app=service-name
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

component scan over __com.ofg.infrastructure.metrics.publishing__:

```
@Configuration
@ComponentScan("com.ofg.infrastructure.metrics")
class MyWebAppConfiguration {
}
```

or add the configuration explicitly

```
@Configuration
@Import(com.ofg.infrastructure.metrics.registry.MetricsConfiguration)
class MyModuleConfiguration {
}
```

## Controller exceptions handling

### Description

Sometimes exceptions roam around like crazy in your system and might forget to catch them. Not to worry - we will come to the rescue! Our __ControllerExceptionHandler__ catches all exceptions there are and will present them in a nice JSON format (assuming that you use our __JsonViewResolver__). 

You are a good programmer so most likely you are using some JSR validation implementations. That's great and we'll be happy to present those errors in a nice way.

Beware that this module is not included in default configuration.

### Example of usage

Let's assume that we have a following controller

```
@RestController
class TestController {
    @RequestMapping(value = "/test", produces = "application/json", method = RequestMethod.POST)
    String test(@RequestBody @Valid TestRequest request, BindingResult result) {
        checkIfResultHasErrors(result)
        return "OK"
    }

    private void checkIfResultHasErrors(BindingResult result) {
        if (result.hasErrors()) {
            throw new BadParametersException(result.getAllErrors())
        }
    }
}

class TestRequest {
    @AssertTrue
    boolean shouldBeTrue
}

```

If validation fails we throw __BadParametersException__ that we catch in __ControllerExceptionHandler__ and using __JsonViewResolver__ we can pretty print that JSON for you!

### Module configuration

If you want to use this module just add a dependency:

```
repositories {
    jcenter()
}

dependencies {
    compile 'com.ofg:micro-infra-spring-base:0.4.1'
}
```

and either

component scan over __com.ofg.infrastructure.web.exception__:

```
@Configuration
@ComponentScan("com.ofg.infrastructure.web.exception")
class MyWebAppConfiguration {
}
```

or add the configuration explicitly

```
@Configuration
@Import(com.ofg.infrastructure.web.exception.ControllerExceptionConfiguration)
class MyModuleConfiguration {
}
```

## JSON View resolving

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

## CorrelationId setting

### Description

We are working with microservices. Many microservices. Imagine a series of 20 microservices processing one request - let's say that we want to grant a loan to a Mr Smith. Since we are professionals we have log collecting tools like [logstash](http://logstash.net/) and [kibana](http://www.elasticsearch.org/overview/kibana/). Now imagine that something broke - an exception occurred. How can you find in those hundreds of lines of logs which ones are related to Mr Smith's case? Correlation id will speed up your work effortlessly.

Since we are using Spring then most likely we can receive or send a request by
- a __@Controller__ annotated controller
- a __@RestController__ annotated controller
- by sending a request via a __RestTemplate__

To deal with all of those approaches we:
- created a filter __CorrelationIdFilter__ that will set a correlation id header named __correlationId__ on your request
- created an aspect __CorrelationIdAspect__ that makes it possible to work with Servlet 3.0 async feature (you have to have a controller method that returns a __Callable__)
- the very same aspect allows checks if you are using a __RestOperations__- base interface of __RestTemplate__. If that is the case then we are setting the __correlationId__ header on the request that you are sending (via __exchange__ method).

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

component scan over __com.ofg.infrastructure.web.filter.correlationid__:

```
@Configuration
@ComponentScan("com.ofg.infrastructure.web.filter.correlationid")
class MyWebAppConfiguration {
}
```

or add the configuration explicitly

```
@Configuration
@Import(com.ofg.infrastructure.web.filter.correlationid.CorrelationIdConfiguration)
class MyModuleConfiguration {
}
```

## Request body logging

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

## Customized rest template

### Description

This module with a customized [RestTemplate](http://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/client/RestTemplate.html).
that gives you:

  - Error handling via __ResponseRethrowingErrorHandler__ - logs error body if it's present and rethrows exception
  - Request factory (__BufferingClientHttpRequestFactory__)  - so that we can access request's body several times throughout request's processing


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

and you can extend this __RestTemplate__ and use it in your own code.

## Abstraction over RestTemplate - bound with service discovery

### Description

You want to send requests to your collaborators. That's good! But do you want to take care of service discovery and request building
 manually from scratch? Of course not! That's why we provide a __ServiceRestClient__ that will take care of everything for you and
 gives you a fluent interface to achieve that.
 
### What does it consist of?

#### ServiceRestClient

The entry point to the abstraction is __ServiceRestClient__. It takes two parameters to its constructor 

  - [__RestOperations__](http://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/client/RestOperations.html) implementation (for example [__RestTemplate__](http://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/client/RestTemplate.html))
  - __ServiceResolver__ which is responsible for find an address entry in Zookeeper for given collaborator. Please check [4finance's micro-deps](https://github.com/4finance/micro-infra-spring/blob/master/micro-deps/README.md) project for more information

Once your __ServiceRestClient__ is created you are ready to send some requests. You have one of two methods to start with

  - __forExternalService()__ - if you want to send a request to an URL (for example http://some.address.com/api/whatever/123)
  - __forService('cola')__ - if you want to  send a request to your collaborator (for example in your _microservice.json_ you have provided a collaborator by name _cola_)

#### HTTP Methods

Ok, so we picked either of them and now we can choose which http method we want to call. You can pick either of these:

  - delete
  - get
  - head
  - options
  - post
  - put
    
#### Request body

Depending on the method you now can have different methods available. Some HTTP methods accept request bodies others don't. So you may have 
 the __body()__ method but it's not obligatory.
     
#### Request headers

You can use the __withHeaders()__ method to provide additional headers. There are some predefined most commonly used methods, but you can 
also provide your own custom headers if you want to.

### Response

You can receive a response in a number of ways:

  - __anObject().ofType(String)__ - converts the body of response to String (you can provide any other type)
  - __aResponseEntity().ofType(String)__ - returns the response as a [ResponseEntity](http://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/http/ResponseEntity.html) with body of type String (you can provide any other type) 
  - __ignoringResponse()__ - doesn't return any type of response
  
There are also some additional custom response returning methods like __forLocation()__ etc. but they are specific for given HTTP methods.

### Example of usage

For more examples please check the specifications available under __com.ofg.infrastructure.web.resttemplate.fluent__ package under
HTTP method named packages.

#### Example of sending to URL

Let's assume that we want to send a request to _http://some.address.com/api/whatever/123_

```
serviceRestClient.forExternalService()
                             .post()
                             .onUrl('http://some.address.com/api/whatever/123')
                             .body('''{"some":"json"}''')
                             .withHeaders()
                                .contentTypeJson()
                             .andExecuteFor()
                             .anObject()
                             .ofType(String)
```

#### Example of sending to collaborator

Let's assume that we want to send a request to a service 'cola' that has registered itself in Zookeeper at address _http://some.address.com_
and we want to call it at path _/api/whatever/123_

```
serviceRestClient.forService('cola')
                 .post()
                 .onUrl('/api/whatever/123')
                 .body('''{"some":"json"}''')
                 .withHeaders()
                    .contentTypeJson()
                 .andExecuteFor()
                 .anObject()
                 .ofType(String)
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

component scan over __com.ofg.infrastructure.web.resttemplate.fluent__:

```
@Configuration
@ComponentScan("com.ofg.infrastructure.web.resttemplate.fluent")
class MyWebAppConfiguration {
}
```

or add the configuration explicitly

```
@Configuration
@Import(com.ofg.infrastructure.web.resttemplate.fluent.ServiceRestClientConfiguration)
class MyModuleConfiguration {
}
```

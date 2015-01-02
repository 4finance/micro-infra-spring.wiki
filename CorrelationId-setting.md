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

### Hystrix

Additionally we support [Hystrix](https://github.com/Netflix/Hystrix). [micro-infra-hystrix](https://github.com/4finance/micro-infra-spring/tree/master/micro-infra-hystrix) component allows propagating correlation ID through Hystrix commands. Because Hystrix uses separate thread pools, correlation ID will get lost. In order to take advantage of request tracking across multiple systems, replace built-in `HystrixCommand` with `CorrelatedCommand`:

```groovy
new CorrelatedCommand<String>(withGroupKey(asKey("KEY"))) {
    String doRun() {
        //your code here
    }
}.execute();
```
### Module configuration

If you want to use only this module just add a dependency:

```groovy
repositories {
    jcenter()
}

dependencies {
    compile 'com.ofg:micro-infra-spring-base:0.6.0'
}
```

and enable this feature via annotation:

```java
@Configuration
@EnableCorrelationId
class MyWebAppConfiguration {

}
```

### Description

You want to send requests to your collaborators. That's good! But do you want to take care of service discovery and request building
 manually from scratch? Of course not! That's why we provide a [`ServiceRestClient`](https://github.com/4finance/micro-infra-spring/blob/master/micro-infra-spring-base/src/main/groovy/com/ofg/infrastructure/web/resttemplate/fluent/ServiceRestClient.groovy) that will take care of everything for you and
 gives you a fluent interface to achieve that.
 
### What does it consist of?

#### ServiceRestClient

The entry point to the abstraction is __ServiceRestClient__. It takes two parameters to its constructor 

  - [__RestOperations__](http://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/client/RestOperations.html) implementation (for example [__RestTemplate__](http://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/client/RestTemplate.html))
  - __ServiceResolver__ which is responsible for find an address entry in Zookeeper for given collaborator. Please check [4finance's micro-deps](https://github.com/4finance/micro-infra-spring/blob/master/micro-deps/micro-deps/README.md) project for more information

Once your __ServiceRestClient__ is created you are ready to send some requests. You have one of two methods to start with

  - __forExternalService()__ - if you want to send a request to an URL (for example http://some.address.com/api/whatever/123)
  - __forService('cola')__ - if you want to  send a request to your collaborator (for example in your _microservice.json_ you have provided a collaborator by name _cola_)

#### HTTP Methods

Ok, so we picked either of them and now we can choose which http method we want to call. You can pick either of these:

  - `delete`
  - `get`
  - `head`
  - `options`
  - `post`
  - `put`
    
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

```groovy
serviceRestClient.forExternalService().
                             post().
                             onUrl('http://some.address.com/api/whatever/123').
                             body('''{"some":"json"}''').
                             withHeaders().
                                contentTypeJson().
                             andExecuteFor().
                             anObject().
                             ofType(String)
```

#### Example of sending to collaborator

Let's assume that we want to send a request to a service 'cola' (where 'cola' is an alias defined in 'microservice.json') that has registered itself in Zookeeper at address _http://some.address.com_
and we want to call it at path _/api/whatever/123_

```groovy
serviceRestClient.forService('cola').
                 post().
                 onUrl('/api/whatever/123').
                 body('''{"some":"json"}''').
                 withHeaders().
                    contentTypeJson().
                 andExecuteFor().
                 anObject().
                 ofType(String)
```

#### Asynchronous retry mechanism

This client has built in retrying mechanism supported:

```groovy
@Autowired
AsyncRetryExecutor executor

serviceRestClient
        .forExternalService()
        .retryUsing(
            executor
                    .withMaxRetries(5)
                    .withFixedBackoff(2_000)
                    .withUniformJitter())
        .delete()
        .onUrl(SOME_SERVICE_URL)
        .ignoringResponseAsync()
```

If you are using retry mechanism, another features is enabled - asynchronous invocation. By appending `Async`
to last method you will get `ListenableFuture` instance. This way you can easily run multiple requests
concurrently, combine them, etc.

#### Hystrix support

Every REST call can be optionally wrapped in [Hystrix](https://github.com/Netflix/Hystrix) command. In case of retries every retry attempt is a separate command:

```groovy
serviceRestClient.forExternalService()
    .get()
    .withCircuitBreaker(
        HystrixCommand.Setter.withGroupKey(HystrixCommandGroupKey.Factory.asKey("Group"))
            .andCommandKey(HystrixCommandKey.Factory.asKey("Command")))
    .onUrl("http://localhost:8080/ping")
    .andExecuteFor()
    .anObject().ofType(String.class)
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

and enable this via annotation:

```java
@Configuration
@EnableServiceRestClient
class MyWebAppConfiguration {

}
```
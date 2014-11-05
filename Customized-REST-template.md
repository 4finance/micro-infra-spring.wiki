### Description

This module with a customized [RestTemplate](http://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/client/RestTemplate.html).
that gives you:

  - Error handling via __ResponseRethrowingErrorHandler__ - logs error body if it's present and rethrows exception
  - Request factory (__BufferingClientHttpRequestFactory__)  - so that we can access request's body several times throughout request's processing


### Module configuration

If you want to use only this module just add a dependency:

```groovy
repositories {
    jcenter()
}

dependencies {
    compile 'com.ofg:micro-infra-spring-base:0.4.1'
}
```

and you can extend this __RestTemplate__ and use it in your own code.

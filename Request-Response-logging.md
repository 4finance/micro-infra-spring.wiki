#### Description

Currently we support two ways of http request/response logging due to backward compatibility need:
*  Request body logging (deprecated since 0.9.8)
*  Request/Response http calls logging (spring controllers and rest clients)

#### Common module configuration

If you want to use only this module just add a dependency:

```groovy
repositories {
    jcenter()
}

dependencies {
    compile 'com.ofg:micro-infra-spring-base:0.9.7'
}
```

and enable this feature via annotation:

```java
@Configuration
@EnableRequestBodyLogging
class MyWebAppConfiguration {

}
```

also you have to explicitly provide __DEBUG__ logging level for this component : 
* com.ofg.infrastructure.web.logging.RequestBodyLoggingContextFilter (old one)
* com.ofg.infrastructure.web.logging.HttpControllerCallLogger com.ofg.infrastructure.web.logging.HttpClientCallLogger (new one)

### Request body logging (deprecated since 0.9.8)

#### Description

This module is responsible for logging request body in debug mode. It registers a __Log4jNestedDiagnosticContextFilter__ extension called __RequestBodyLoggingContextFilter__. 

#### Example of usage

You can provide max payload that should be printed in logs by providing a property like presented below (example for a payload of 1000 chars).

```
request.payload.logging.maxlength:1000
```

### Request/Response http calls logging (spring controllers and rest clients)

#### Description

This module is responsible for logging entire HTTP communication for incoming and outgoing requests for new developed HTTP components. In the log file you can find now information about every custom call such as: URL, HEADERs, STATUS and BODY. It registers a __HttpControllerCallLogger__ and __HttpClientCallLogger__ which performs necessary work for you. New logging mechanism introduces few additional features such as (data in logs files) :

*  configurable whitelist/blacklist per CONTEXT and HTTP method
*  filtering HTTP request/response headers
*  fields obfuscation for request/response body (JSON/XML)

#### Example of usage

By default all communication is logged with exception of all communication performed by internal mechanisms of micro-infra-spring such as swagger/metrics/... and etc. 





  
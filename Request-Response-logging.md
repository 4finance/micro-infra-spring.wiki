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

By default all communication is logged with exception of all communication performed by internal mechanisms of micro-infra-spring such as swagger/metrics/... and etc. 

#### Example of usage

Configuration of logging mechanism should be located in application.properties file and it is done by adding new elements in config collection as follows:

```
logs.config[i].skipAll = false
logs.config[i].methodPattern = .*
logs.config[i].urlPattern = /logTestJsonSkipHeaders.*
logs.config[i].filteredReqHeaders[j] = header-req-to-remove-1
logs.config[i].filteredReqHeaders[j] = header-req-to-remove-2
logs.config[i].filteredResHeaders[k] = header-res-to-remove-1
logs.config[i].filteredResHeaders[k] = header-res-to-remove-2
logs.config[i].filteredResFields[l] = acceptNews
logs.config[i].filteredResFields[l] = actualFrom
logs.config[i].filteredResFields[l] = location2
logs.config[i].filteredResFields[l] = declaredBudget
logs.config[i].filteredReqFields[m] = acceptNews
logs.config[i].filteredReqFields[m] = actualFrom
logs.config[i].filteredReqFields[m] = location2
logs.config[i].filteredReqFields[m] = declaredBudget
```
where:
* __i__ - index of element in config collection (values: from 1 .. n, value 0 is reserved by default config please do not use it)
* __skipAll__ - allows on omitting logs creation for defined element (values true/false)  
* __methodPattern__ - RegEx pattern with definition of allowed HTTP method for which config element should be applied 
* __urlPattern__ - RegEx pattern with definition of allowed HTTP context (part of URL) for which config element should be applied 
* __j__ - index of element in collection with definition of HTTP request headers which should be skipped in time of logs creation (values: from 0 .. n)
* __k__ - index of element in collection with definition of HTTP response headers which should be skipped in time of logs creation (values: from 0 .. n)
* __m__ - index of element in collection with definition of request body field name which should be obfuscated in time of logs creation (values: from 0 .. n)
* __l__ - index of element in collection with definition of response body field name which should be obfuscated in time of logs creation (values: from 0 .. n)
* __filteredReqHeaders__ - collection that stores request headers names to filter 
* __filteredResHeaders__ - collection that stores response headers names to filter 
* __filteredReqFields__ - collection that stores filed names to obfuscate from request body 
* __filteredResFields__ - collection that stores filed names to obfuscate from response body 






  
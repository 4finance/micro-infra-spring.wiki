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

#### Definition

Configuration of logging mechanism should be located in application.properties file and it is done by adding new elements in config collection as follows:

```
logs.config[i].skipAll = false
logs.config[i].methodPattern = .*
logs.config[i].urlPattern = /logTestJsonSkipHeaders.*
logs.config[i].filteredReqHeaders[j] = header-req-to-remove-1
logs.config[i].filteredResHeaders[k] = header-res-to-remove-1
logs.config[i].filteredResFields[l] = acceptNews
logs.config[i].filteredReqFields[m] = acceptNews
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

#### Body obfuscation

There is ability to remove some parts of XML/JSON body from logged message. It is possible by following configuration :

```
logs.config[i].skipAll = false
logs.config[i].methodPattern = POST
logs.config[i].urlPattern = /logTestObfuscation
logs.config[i].filteredResFields[l] = field-name-to-obfuscate
logs.config[i].filteredReqFields[k] = field-name-to-obfuscate 
```

Output log when ever fields name will occur in body for method POST and URL context ```/logTestObfuscation``` it will be :
 * in XML request/response ```<acceptNews>REMOVED</acceptNews>```
 * in JSON request/response ```acceptNews:REMOVED```

#### ObfuscationFieldStrategy customization 

It is possible to define custom obfuscation service and override current mechanism which replace field with ```REMOVED``` string. All you need to do is to create spring bean with new class that implements ```ObfuscationFieldStrategy``` interface and add @Primary spring annotation.

#### PayloadObfuscator customization 

Currently micro-infra-spring supports two types of payloads that can be obfuscated in logging mechanism :  XML and JSON. If it is required you can introduce handling for new types of payloads by creation of spring bean with new class that extends AbstractPayloadObfuscator and provide proper implementation of abstract methods.

#### Example of usage

```
logs.config[1].skipAll = false
logs.config[1].methodPattern = POST
logs.config[1].urlPattern = /logTestJsonSkipHeaders
logs.config[1].filteredReqHeaders[0] = header-req-to-remove-1
logs.config[1].filteredReqHeaders[1] = header-req-to-remove-2
logs.config[1].filteredResHeaders[0] = header-res-to-remove-1
logs.config[1].filteredResHeaders[1] = header-res-to-remove-2
```
Removes headers:  ```header-req-to-remove-1, header-req-to-remove-2 ``` from request/response log message for all HTTP POST calls and with URL context ```/logTestJsonSkipHeaders```    


```
logs.config[2].skipAll = false
logs.config[2].methodPattern = POST
logs.config[2].urlPattern = /logTestJsonObfuscateFieldsMsg
logs.config[2].filteredReqFields[0] = companyBankAccount
logs.config[2].filteredReqFields[1] = activeFrom
logs.config[2].filteredReqFields[2] = limit
logs.config[2].filteredReqFields[3] = requiredAdditionalDocuments
```
Obfuscates request body fields with name : ```companyBankAccount , activeFrom , limit, requiredAdditionalDocuments ``` from log message for all HTTP POST calls and with URL context ```/logTestJsonObfuscateFieldsMsg```  

```
logs.config[3].skipAll = false
logs.config[3].methodPattern = GET
logs.config[3].urlPattern = /logTestJsonObfuscateFieldsMsg
logs.config[3].filteredResFields[0] = companyBankAccount
logs.config[3].filteredResFields[1] = activeFrom
logs.config[3].filteredResFields[2] = limit
logs.config[3].filteredResFields[3] = requiredAdditionalDocuments
```
Obfuscates response body fields with name : ```companyBankAccount , activeFrom , limit, requiredAdditionalDocuments ``` from log message for all HTTP GET calls and with URL context ```/logTestJsonObfuscateFieldsMsg ``` 


```
logs.config[4].skipAll = true
logs.config[4].methodPattern = .*
logs.config[4].urlPattern = /logTestJsonSkip
```
No logs messages for all HTTP GET calls and with URL context ```/logTestJsonSkip ``` 


Yaml configuration

```
logs:
   config:
      - skipAll: true
        methodPattern: ".*"
        urlPattern: "/api-docs.*|/autoconfig|/configprops|/dump|/info|/metrics.*|/mappings|/trace|/swagger.*|.*\\.png|.*\\.css|.*\\.js|.*\\.html"
      - skipAll: false
        methodPattern: POST
        urlPattern: "/partners/[0-9]+/agents/[0-9]+/customers/.*/applications"
        filteredReqFields: ["signature"]
      - skipAll: true
        methodPattern: POST
        urlPattern: "/ws/partner-documents/agreement"
      - skipAll: true
        methodPattern: POST
        urlPattern: "/ws/clients/[0-9]+/attachments"
      - skipAll: false
        methodPattern: POST
        urlPattern: "/ws/communication/notification"
        filteredReqFields: ["data"]
```  
### Description

It's nice to know that your application is up and running, isn't it? We monitor our microservices via Zabbix that pings to our controllers. If you want to you can do the same by picking this module.

Annotation `@EnableHealthCheck` imports __HealthCheckConfiguration__ , that are registering the following controllers:
* __PingController__ that if you send a __GET__ request to __/ping__ it will respond with __OK__ if it's alive,
* __CollaboratorsConnectivityController__ sending back connection status with other services on every __GET__ request sent to __/collaborators__
* __MicroserviceConfigurationController__ providing the content of microservice configuration file used by the service

### Get current microservice configuration

User can fetch the current configuration of a microservice sending __GET__ request to the __MicroserviceConfigurationController__ endpoint. The name of the endpoint is set to `microservice.json` by default however it can be changed using `endpoints.microservicejson.id` configuration parameter.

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
@EnableHealthCheck
class MyWebAppConfiguration {

}
```
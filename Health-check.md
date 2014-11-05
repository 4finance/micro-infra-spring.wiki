### Description

It's nice to know that your application is up and running, isn't it? We monitor our microservices via Zabbix that pings to our controllers. If you want to you can do the same by picking this module.

Annotation `@EnableHealthCheck` imports __HealthCheckConfiguration__ , that are registering two controllers:
* __PingController__ that if you send a __GET__ request to __/ping__ it will respond with __OK__ if it's alive,
* __CollaboratorsConnectivityController__ sending back connection status with other services on every __GET__ request sent to __/collaborators__


### Module configuration

If you want to use only this module just add a dependency:

```groovy
repositories {
    jcenter()
}

dependencies {
    compile 'com.ofg:micro-infra-spring-base:0.5.5-SNAPSHOT'
}
```

and enable this feature via annotation:

```java
@Configuration
@EnableHealthCheck
class MyWebAppConfiguration {

}
```
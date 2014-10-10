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
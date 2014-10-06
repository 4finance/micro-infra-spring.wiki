## Parts of base module (micro-infra-spring-base)

- [Service discovery](#service-discovery)
- [Spring environment setup](#spring-environment-setup)
- [Health check](#health-check)
- [Metrics publishing](#metrics-publishing)
- [Controller exceptions handling and JSON View resolving](#controller-exceptions-handling-and-json-view-resolving)
- [CorrelationId setting](#correlationid-setting)
- [Request body logging](#request-body-logging)
- [Customized rest template](#customized-rest-template)
- [Abstraction over RestTemplate - bound with service discovery](#abstraction-over-resttemplate---bound-with-service-discovery)


***


## Service discovery

### Description

This project reuses the beans and configurations set up in the [micro-deps-spring-config](https://github.com/4finance/micro-deps-spring-config) project. Please check the documentation of that project to receive more in depth information about its content.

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
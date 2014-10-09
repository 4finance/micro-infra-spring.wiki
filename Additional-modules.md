### Additional modules

#### Reactor module (micro-infra-spring-reactor)

- [CorrelationId setting for Spring Reactor](#correlationid-setting-for-spring-reactor)
- [CorrelationId setting for Apache Camel with Spring](#correlationid-setting-for-apache-camel-with-spring)

***


## CorrelationId setting for Spring Reactor

### Description

You're using Spring Reactor? Good for you! Are you using __ringBuffer__ as your default dispatcher? Great! Did you remember to pass correlationId
  to your new thread? Most likely not. With our approach you will never have to worry about it.
  
__NOTE!!__

> This approach works only for Spring Reactor Java based approach!!!

### Example of usage

Example of usage for the following scenario:
   - We have a __Config__ class for SpringBoot autoconfiguration
   - We have a __MySender__ class that sends an __com.ofg.infrastructure.reactor.event.ReactorEvent__ using Reactor
   - We have a __MySubscriber__ class that subscribes to 'key' channel and executes logic from the annotated method
   
```
@Configuration
@EnableReactor
@ComponentScan
@EnableAutoConfiguration
class Config {
}

@Component
class MySender {
     @Autowired public Reactor reactor
 
     void sendsEvent() {
         reactor.notify('key', ReactorEvent.wrap('data'))
     }
}

@Component
class MySubscriber {
     @Autowired public Reactor reactor

     @Selector('key')
     void receive(Event<String> event) {
        // do some logic upon receiving messages
     }
  
     Reactor getReactor() {
         return reactor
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
    compile 'com.ofg:micro-infra-spring-reactor:0.4.1'
}
```

and either

component scan over __com.ofg.infrastructure.reactor__:

```
@Configuration
@ComponentScan("com.ofg.infrastructure.reactor")
class MyWebAppConfiguration {
}
```

or add the configuration explicitly

```
@Configuration
@Import(com.ofg.infrastructure.reactor.aspect.ReactorAspectConfiguration)
class MyModuleConfiguration {
}
```

## CorrelationId setting for Apache Camel with Spring

### Description

TODO

### Example of usage

TODO   

### Module configuration

TODO
By default ServiceRestClient will rethrow exceptions from underlying [RestTemplate](http://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/client/RestTemplate.html) class when server returns HTTP error codes. Sometimes this behaviour is unwanted, because server may send additional data in request body which may be important for further processing. Rethrowing exceptions may be disabled by defining custom ResponseErrorHandler and passing it to [RestTemplate](http://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/client/RestTemplate.html). Check example code below:

```java
import java.io.IOException;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpStatus;
import org.springframework.http.client.ClientHttpResponse;
import org.springframework.web.client.ResponseErrorHandler;
import org.springframework.web.client.RestOperations;
import org.springframework.web.client.RestTemplate;

import com.ofg.infrastructure.discovery.ServiceConfigurationResolver;
import com.ofg.infrastructure.discovery.ServiceResolver;
import com.ofg.infrastructure.web.resttemplate.fluent.ServiceRestClient;

@Configuration
public class QuietServiceRestClientConfiguration {

    public static final String QUIET_QUALIFIER = "quietQualifier";

    @Bean
    @Qualifier(QUIET_QUALIFIER)
    ServiceRestClient quietServiceRestClient(ServiceResolver serviceResolver,
                                                    ServiceConfigurationResolver configurationResolver,
                                                    @Qualifier(QUIET_QUALIFIER) RestOperations restOperations) {
        return new ServiceRestClient(restOperations, serviceResolver, configurationResolver);
    }

    @Bean
    @Qualifier(QUIET_QUALIFIER)
    public RestOperations quietRestOperations() {
        RestTemplate restTemplate = new RestTemplate();
        restTemplate.setErrorHandler(new QuietResponseErrorHandler());
        return restTemplate;
    }

    class QuietResponseErrorHandler implements ResponseErrorHandler {

        private final Logger log = LoggerFactory.getLogger(QuietResponseErrorHandler.class);

        @Override
        public boolean hasError(ClientHttpResponse response) throws IOException {
            HttpStatus.Series series = response.getStatusCode().series();
            return (HttpStatus.Series.CLIENT_ERROR.equals(series) || HttpStatus.Series.SERVER_ERROR.equals(series));
        }

        @Override
        public void handleError(ClientHttpResponse response) throws IOException {
            log.warn("HTTP error received: {} {}", response.getStatusCode(), response.getStatusText());
        }
    }

}
```

For micro-infra-spring 2 (or newer) you please use `ZookeeperDependencies` instead of deprecated `ServiceConfigurationResolver`. 
Therefore method `quietServiceRestClient` should look like this:
```java
@Bean
@Qualifier(QUIET_QUALIFIER)
ServiceRestClient quietServiceRestClient(ServiceResolver serviceResolver,
										 ZookeeperDependencies zookeeperDependencies,
										 @Qualifier(QUIET_QUALIFIER) RestOperations restOperations,
										 Trace trace) {
	return new ServiceRestClient(restOperations, serviceResolver, zookeeperDependencies, trace);
}
```
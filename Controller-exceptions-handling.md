### Description

Sometimes exceptions roam around like crazy in your system and might forget to catch them. Not to worry - we will come to the rescue! Our __ControllerExceptionHandler__ catches all exceptions there are and will present them in a nice JSON format (assuming that you use our __JsonViewResolver__). 

You are a good programmer so most likely you are using some JSR validation implementations. That's great and we'll be happy to present those errors in a nice way.

Beware that this module is not included in default configuration.

### Example of usage

Let's assume that we have a following controller

```
@RestController
class TestController {
    @RequestMapping(value = "/test", produces = "application/json", method = RequestMethod.POST)
    String test(@RequestBody @Valid TestRequest request, BindingResult result) {
        checkIfResultHasErrors(result)
        return "OK"
    }

    private void checkIfResultHasErrors(BindingResult result) {
        if (result.hasErrors()) {
            throw new BadParametersException(result.getAllErrors())
        }
    }
}

class TestRequest {
    @AssertTrue
    boolean shouldBeTrue
}

```

If validation fails we throw __BadParametersException__ that we catch in __ControllerExceptionHandler__ and using __JsonViewResolver__ we can pretty print that JSON for you!

### Module configuration

If you want to use this module just add a dependency:

```
repositories {
    jcenter()
}

dependencies {
    compile 'com.ofg:micro-infra-spring-base:0.4.1'
}
```

and either

component scan over __com.ofg.infrastructure.web.exception__:

```
@Configuration
@ComponentScan("com.ofg.infrastructure.web.exception")
class MyWebAppConfiguration {
}
```

or add the configuration explicitly

```
@Configuration
@Import(com.ofg.infrastructure.web.exception.ControllerExceptionConfiguration)
class MyModuleConfiguration {
}
```
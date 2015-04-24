# Description

*Stub Runner Spring* is a Spring configuration of the [Stub Runner project](https://github.com/4finance/micro-infra-spring/blob/master/stub-runner/stub-runner/README.md). It also is a part of the [Micro Deps Spring Config project](https://github.com/4finance/micro-infra-spring/blob/master/micro-deps/README.md).

This is the 4finance implementation of the [Consumer Driven Contracts](http://martinfowler.com/articles/consumerDrivenContracts.html).

# How does it work?

**Stub Runner Spring follows the pattern:**

- As a part of the microservice deps set up *Stub Runner Spring* takes care of downloading the latest stub mappings from the provided repository. 
- It sets up a Wiremock instance for each collaborator of the given microservice. 
- All of those Wiremock instances register themselves under the testing Zookeeper instance under the path present in the microservice descriptor (e.g. micoservice.json file)
- When you pick a given collaborator it will be searched for in the testing Zookeeper instance

**Ensuring that stubs are up to date:**

Looking for the latest stub definitions and downloading them from a remote repository can take a serious amount of time. Thus Stub Runner will first look for stubs in the local repository, and only then in the remote.

To ensure you're using the latest stubs, set configuration property `stubrunner.skip-local-repo=true` (default is `false`). Continuous Integration environments should always have this property set to `true`.

# Configuration

Properties that can be configured are (we present also their default values):

```ini
# minPortValue min port value of the Wiremock instance for the given collaborator
stubrunner.port.range.min=10000

# maxPortValue max port value of the Wiremock instance for the given collaborator
stubrunner.port.range.max=15000

# stubRepositoryRoot root URL from where the JAR with stub mappings will be downloaded
stubrunner.stubs.repository.root=http://nexus.4finance.net/content/repositories/Pipeline

# stubsGroup group name of the dependency containing stub mappings
stubrunner.stubs.group=com.ofg

# stubsModule module name of the dependency containing stub mappings
stubrunner.stubs.module=stub-definitions

# when set to **true**, stubs already in local repository are used instead of calling remote repository. If the stubs haven't been found a request will be sent to the remote repository
stubrunner.work-offline=false
```
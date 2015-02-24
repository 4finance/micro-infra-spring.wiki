## Tips and tricks

 - build project with `--parallel --configure-on-demand` - on multi-core machines it can decrease the build time by 20%+

## Troubleshooting

> When running tests I get `java.security.InvalidKeyException: No installed provider supports this key: javax.crypto.spec.SecretKeySpec`

Make your JDK has Java JCE installed: [for Java 7](http://www.oracle.com/technetwork/java/javase/downloads/jce-7-download-432124.html) and [Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html). This is needed because [[Centralized configuration management]] requires strong cryptographic algorithms for encrypting keys.

Alternatively you can use [OpenJDK](http://openjdk.java.net/).

It is possible to disable all decryption related tests with `-DdisableDecryptionTests=true`.

Note. On systems with not compliant JDK only one test will fails to indicate the problem and explain possible solutions. To see all failing decryption related tests set `-DdisableDecryptionTests=false`.

> Why running tests in Idea fails with `Exception in thread "org.spockframework.runtime.RunContext.stop()" java.lang.AbstractMethodError`?

~~**Workaround**. Locally change Spock dependencies for in build.gradle for micro-deps-spring-test-config from `"org.spockframework:spock-core:$spock07Version"` to `"org.spockframework:spock-core"`.~~

There should not be any problem with running tests from Idea anymore.

> How can I install SNAPSHOT version to local repository to test with other project (e.g. boot-microservice)?

Gradle build uses `maven-publish` plugin. To install current version into local Maven repository use:

    ./gradlew  publishToMavenLocal

To get know which version will be installed use:

    ./gradlew currentVersion

or in short:

    ./gradlew cV

**Note**. Due to [issue #14](https://github.com/4finance/stub-runner/issues/14) in Axion to not override downloaded release version you should always have local commit before installing the SNAPSHOT version (uncommitted local changes do not count).
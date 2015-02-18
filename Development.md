# Troubleshooting

> When running tests I get `java.security.InvalidKeyException: No installed provider supports this key: javax.crypto.spec.SecretKeySpec`

Make your JDK has Java JCE installed: [for Java 7](http://www.oracle.com/technetwork/java/javase/downloads/jce-7-download-432124.html) and [Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html). This is needed because [[Centralized configuration management]] requires strong cryptographic algorithms for encrypting keys.

Alternatively you can use [OpenJDK](http://openjdk.java.net/).

It is possible to disable all decryption related tests with `-DdisableDecryptionTests=true`.

Note. On systems with not compliant JDK only one test will fails to indicate the problem and explain possible solutions. To see all failing decryption related tests set `-DdisableDecryptionTests=false`.

> Why running tests in Idea fails with `Exception in thread "org.spockframework.runtime.RunContext.stop()" java.lang.AbstractMethodError`?

### Workaround

Locally change Spock dependencies for in build.gradle for micro-deps-spring-test-config from `"org.spockframework:spock-core:$spock07Version"` to `"org.spockframework:spock-core"`.
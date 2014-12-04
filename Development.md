# Troubleshooting

> When running tests I get `java.security.InvalidKeyException: No installed provider supports this key: javax.crypto.spec.SecretKeySpec`

Make your JDK has Java JCE installed: [for Java 7](http://www.oracle.com/technetwork/java/javase/downloads/jce-7-download-432124.html) and [Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html). This is needed because [[Centralized configuration management]] requires strong cryptographic algorithms for encrypting keys.

Alternatively you can use [OpenJDK](http://openjdk.java.net/).

It is also possible to disable all decryption related test with `-DdisableDecryptionTests=true`.
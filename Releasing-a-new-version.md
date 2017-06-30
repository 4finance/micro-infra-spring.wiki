# Releasing a new version
## Trigger a release process

micro-infra-spring is released automatically using [micro-common-release](https://github.com/4finance/micro-common-release/) mechanism. To trigger a new release process it is enough to put somewhere into a commit message a magic command `[#DO_RELEASE]`. It doesn't have to be in the first line, e.g.

```
git commit -m "Trigger release" -m "[#DO_RELEASE]" --allow-empty
```

More details are available in [micro-common-release wiki](https://github.com/4finance/micro-common-release/wiki).

## Release legacy version

Legacy micro-infra-spring version is released manually using [micro-common-release](https://github.com/4finance/micro-common-release/) mechanism. Before you start releasing make sure you are a member of 4Finance organization in GitHub and Bintray. To make release execute:
```
git checkout legacy
git pull

./gradlew release -Prelease.localOnly -PlocalRelease
./gradlew finalizeRelease -PlocalRelease
./gradlew publishUploadedArtifacts -PlocalRelease
```

For more details or in case of any problems see [micro-common-release wiki#manual-release](https://github.com/4finance/micro-common-release/wiki#manual-release)

## Release notes

The person triggering a release should also create a [release notes](https://github.com/4finance/micro-infra-spring/releases) using GitHub interface (manually due to [#12](https://github.com/4finance/micro-common-release/issues/12)).

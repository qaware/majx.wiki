[TOC levels=1-3]: # "#### Table of Contents"

#### Table of Contents
- [Distributions](#distributions)
  - [Basics](#basics)
  - [Tasks](#tasks)
  - [Adding files to the distribution](#adding-files-to-the-distribution)
- [Publishing](#publishing)
  - [Installing to the local maven repo](#installing-to-the-local-maven-repo)
  - [Inspecting the generated pom](#inspecting-the-generated-pom)
- [Releases](#releases)
  - [Build, Tag and Bintray Upload](#build-tag-and-bintray-upload)
  - [Creating the GitHub release and attaching the distribution](#creating-the-github-release-and-attaching-the-distribution)
  - [Syncing the artifacts from bintray to maven central](#syncing-the-artifacts-from-bintray-to-maven-central)
- [License Headers](#license-headers)
  - [Add license headers](#add-license-headers)
  - [Validate license headers](#validate-license-headers)

# Distributions

## Basics

The gradle build makes use of the `distribution` plugin. We don't use
the default `main` distribution. Instead, we configure a custom
distribution called `release`.

Per default a distribution contains the files in `src/$dist.name/dist`,
in our case this is `src/release/dist`.

In addition, we configure to include additional files in `build.gradle`:

- All `*.jar` files from `build/libs`
- The `README.md` file
- The `LICENSE` file

## Tasks

This configuration adds the following tasks

| Task                  | Description                                                                                  |
|:----------------------|:---------------------------------------------------------------------------------------------|
| `installReleaseDist`  | Create uncompressed distribution in `build/install`                                          |
| `releaseDistTar`      | Build the release dist tar file in `build/distributions`                                     |
| `releaseDistZip`      | Build the release dist zip file in `build/distributions`                                     |
| `assembleReleaseDist` | Build the release tar and zip files by invoking the tasks `releaseDistTar`, `releaseDistZip` |

## Adding files to the distribution

To add additional files to the distribution either

- Place the file into `src/release/dist`. Contents of this dir are
  included by default.
- Add the files to the `distributions.release.contents` configuration in
  `build.gradle`

:information_source: Without any configuration, only the files in
`src/$release.name/dist` are added to the distribution. If this dir is
empty, the dist archives will not be created at all.

# Publishing

## Installing to the local maven repo

To publish the jars and pom to the local maven repo run

```gradle
./gradlew publishMajxPublicationToMavenLocal
```

## Inspecting the generated pom

Run

```shell
./gradlew generatePomFileForMajxPublication
```

See file `build/publications/majx/pom-default.xml`

# Releases

## Build, Tag and Bintray Upload

To release a new version do the following

Switch to master branch

```shell
git checkout master
```

Merge `develop` branch that contains the changes you want to release

```shell
git merge --ff-only develop
git push
```

Perform release. The release task will prompt to confirm (or change) the
release version and the next development version.

```shell
./gradlew release -PbintrayUsername={bintrayUsername} -PbintrayApiKey={bintrayApiKey}
```

This task will:

- perform several checks (see
  [gradle-release plugin](https://github.com/researchgate/gradle-release#introduction)
  and `release` section in `build.gradle` for effective config)
- unsnapshot the version / set the release version
- update the version number in the README by running task
  `updateVersionInReadme`
- tag the release
- build
- set the next development (SNAPSHOT) version
- push the new commits
- upload the new release to bintray

## Creating the GitHub release and attaching the distribution

You don't have to create the release or upload the archives manually.

When the tagged commit is built by travis, it will create the release
based on the tag and upload the distribution archives and attach them to
the new github release automatically. For this it uses an encrypted
OAuth token issued by me (clboettcher). See `deploy` section in
`.travis.yml`.

Just wait until the build is finished. Then you can edit the release
description.

## Syncing the artifacts from bintray to maven central

The sync happens manually on a per release basis. It needs to be
triggered by an admin of [qaware-oss](https://bintray.com/qaware-oss).

# License Headers

## Add license headers

If the build fails with an exception like the following a license header  
is missing:

```shell
> Task :licenseMain FAILED

FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':licenseMain'.
> License violations were found: /home/cb/Projekte/majx/majx/src/main/kotlin/de/qaware/majx/MatcherConfig.kt}
```

To add missing license headers run

```shell
./gradlew licenseFormat
```

Output should look like this:

```shell
./gradlew licenseFormat
Updating license header in: src/main/kotlin/de/qaware/majx/MatcherConfig.kt
```

## Validate license headers

To validate that license headers are in place and contain the correc
text run:

```shell
./gradlew license
```

In case of an error, the output looks like

```shell
./gradlew license
Missing header in: src/main/kotlin/de/qaware/majx/JsonMatcher.kt
> Task :licenseMain FAILED
```


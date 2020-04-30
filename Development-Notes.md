# Distributions

## Basics

The gradle build makes use of the `distribution` plugin. We don't use
the default `main` distribution. Instead, we configure a custom
distribution called `release`.

Per default a distribution contains the files in `src/$dist.name/dist`, in
our case this is `src/release/dist`.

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

# Releases

To release a new version do the following

Switch to master branch

```bash
git checkout master
```

Merge `develop` branch that contains the changes you want to release

```bash
git merge --ff-only develop
git push
```

Perform release. The release task will prompt to confirm (or change) the
release version and the next development version.

```bash
./gradlew release -PbintrayUsername={bintrayUsername} -PbintrayApiKey={bintrayApiKey}
```
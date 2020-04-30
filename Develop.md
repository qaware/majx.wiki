# Distributions

## Basics

The gradle build makes use of the `distribution` plugin. We configure a
custom distribution called `release` It is configured in the build
script to include the files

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

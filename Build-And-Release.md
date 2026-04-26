## Development Environment

**ArgusTransfer** is developed using Jetbrains Rider.

The following tools are used by Sam's development team:

  - Jetbrains Rider
  - Git Extensions

## Build

The ArgusTransfer solution contains two *build* configurations:

  - debug: used while developing new features
  - release: used to create a build for release

## Release

The ArgusTransfer libraries are released as nuget packages on https://nuget.org. The release process is automated with a Github Action that is invoked manually and is provided the version number: https://github.com/samgerene/ArgusTransfer/actions/workflows/release.yml

Before a release can be made, the following steps shall be followed and executed:

  1. Run all unit tests and verify that they pass (with the exception of those tests that may need a running server)
  1. Make sure the version numbers of the projects are incremented when things have changed; the project makes use of [SEMVER](https://semver.org/).
  1. Update the `<PackageReleaseNotes>` in the .csproj files; this will be visible on https://nuget.org and the content will be used to create a draft release note when invoking the [release Github Action](https://github.com/samgerene/ArgusTransfer/actions/workflows/release.yml)

Execute the [release action](https://github.com/samgerene/ArgusTransfer/actions/workflows/release.yml) once this has completed do the following steps

  1. Via the GitHub web-ui, update the `draft release`. The description includes the contents of the <PackageReleaseNotes> for each project in the solution
  1. rebase **master** from **development** and push to remote
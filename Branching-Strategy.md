Due to the need to potentially maintain multiple "production" versions simultaneously, the NCI.OCPL.API.Shared repository uses a different branching strategy than most repositories in the NCIOCPL organization.

## Justification

This repository is for the maintenance of NuGet packages providing functionality common across the suite of digital platform APIs (e.g. dependency injection setup for Elasticsearch, testing tools, logging etc.). Some changes to the libraries (e.g. support for Elasticsearch 5.x vs 7.x) will constitute breaking changes and because it's not possible to update all the APIs simultaneously, there is a need to be able to create new releases while still allowing for the possibility of maintenance for older releases.

## Branches

Because there are multiple "current releases," and in order to avoid confusion with other repositories where `main` is the most recent production code, there is no `main` branch. (See [Production](#Production).)


### Production

Code for "production" releases is found in the `v#.x` branches, reflecting the major release number (e.g. `v1.x`, `v2.x`). So release `v1.0.2` is a tag in the history of the `v1.x` branch and `v2.1.3` is a tag in the history of the `v2.x` branch.

It is possible that branch names should account for the minor version number (e.g. `v1.0.x`, `v1.1.x`, etc.). We'll see how this works out in practice.

### New Development

New development is done against the `develop` branch. Work in the `develop` branch is _always_ released into the highest numbered production version. So if the branches `v1.x` and `v2.x` exist, work in `develop` is always released into `v2.x`.  (Also, see [Maintenance branches](#Maintenance).)

Ideally, once a new major version branch is created, the previous major version is frozen except for necessary bug fixes.

### Maintenance

Bug fixes and new functionality are first done against the `develop` branch. Ideally, there will be no need to backport a new feature to an older release.

If a bugfix needs to be backported to an older release, a "bugfix" branch is created (e.g. `bugfix/v1.0.8`), and as part of the release process, the bugfix branch is merged to its parent branch.
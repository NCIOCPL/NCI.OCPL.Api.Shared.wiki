All Web APIs share a common Elasticsearch installation.

The APIs use the latest v7.x release. [Support for v7.x ends January 15, 2026](https://www.elastic.co/support/eol).

The high-level steps are:
1. Install Elasticsearch on the dev tier.  Multiple versions can co-exist on the same server as long as they use different port numbers.
2. Update the NuGet packages.
3. Perform integration testing of the updated NuGet packages with one or more APIs.
4. Build and publish the finalized (non-Beta) NuGet packages.
5. Build the release versions of the APIs
6. Deploy the new Elasticsearch and API versions up the tiers.

## Updating the NuGet packages

The APIs share the `NCI.OCPL.Api.Common` and `NCI.OCPL.Api.Common.Testing` nuget packages.  The APIs access Elasticsearch via `NCI.OCPL.Api.Common`.

1. If necessary, update the `NEST` and `NEST.JsonNetSerializer` nuget dependencies in the `NCI.OCPL.Api.Common` and `NCI.OCPL.Api.Common.Testing` projects (this repository) to reflect the new Elasticsearch version.
  - In general, the Elasticsearch nuget packages will work with any server version having the same major version number.  (e.g. the `v7.9.x` nuget packages will work with the 7.17.x` server.)
  - Older nuget packages will, of course, not be able to access new capabilities in newer server versions.
2. Update the shared code.
   - Breaking changes due to the new Elasticsearch version.
   - Elasticsearch version in `integration-tests/docker-nciocpl-api-common
/docker-compose.yml`
   - Elasticsearch version in `.github/workflows/workflow.yml` (build for the nuget packages).
   - Elasticsearch version in `.github/workflows/common-api-ci.yml` (shared build for the APIs).
3. [Publish a **BETA** version](Building-the-code#beta-nuget-package) of the NuGet packages.

### Integration testing of the NuGet packages

The APIs use the `NCI.OCPL.Api.Common` package for their communications with Elasticsearch (specific queries are part of the individual API assemblies).  To verify that the NuGet packages will work with the assemblies.

1. Modify the API project's `.csproj` file to reference the **BETA** version of the `NCI.OC PL.Api.Common` package.
2. Modify the API's test project's `.csproj` file to reference the **BETA** version of the `NCI.OC PL.Api.Common.Testing` package.
3. Run the API's unit and integration tests.
4. If the tests are successful, [publish a release build of the NuGet packages](Release-Process)
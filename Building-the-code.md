
# Local build

In the project root, run `dotnet build`.

Unit tests may be run via `dotnet test`.

Integration tests are run via the `integration-test-harness` project in `<project_root>/test/integration-test-harness`, however, this includes `NCI.OCPL.Api.Common` as project, not as a nuget package.

# Release Build

See the [Release Process](Release-Process) for detailed steps for building nuget packages for to be consumed by the APIs.

# Beta Nuget Package

1. Set up access to the GitHub Nuget repository:
   1. On GitHub, create a [Personal Access Token](https://github.com/settings/tokens/) with a descriptive name such as "Publish NuGet Packages."
   2. Assign the token the `packages:write` scope and save it.
   3. Copy the token's value.
   4. From the command prompt, and outside any .Net project's directory tree, run the following command (all one line), substituting your username and the token value:
   ```bash
    dotnet nuget add source https://nuget.pkg.github.com/nciocpl/index.json --name github --username <YOUR_GITHUB_USERNAME> --password <THE_TOKEN_VALUE> --store-password-in-clear-text
   ```
1. Edit the `<Version>` node in `src/NCI.OCPL.Api.Common/NCI.OCPL.Api.Common.csproj` and `src/NCI.OCPL.Api.Common.Testing/NCI.OCPL.Api.Common.Testing.csproj`
   - Set the value to the new version number and append `-beta` or similar.  (e.g. `<Version>3.0.0-beta</Version>`)
   - The two packages should have the same version number.
   - This is the exact version string you'll use when consuming the packages.
1. Create the nuget packages
   ```bash
   dotnet pack --configuration Release --output out src/NCI.OCPL.Api.Common
   dotnet pack --configuration Release --output out src/NCI.OCPL.Api.Common.Testing
   ```
1. This will create two package files, e.g. `NCI.OCPL.Api.Common.3.0.0-beta.nupkg` and `NCI.OCPL.Api.Common.Testing.3.0.0-beta.nupkg`
1. Publish the package to GitHub via `dotnet nuget push out/*.nupkg`
   - If you have multiple nuget sources enabled (run `dotnet nuget list source`), you will need to include the `--source source_name` option.
   - Alternatively, you can create a local nuget source
     1. `mkdir ~/mynuget`
     2. `dotnet nuget add source ~/mynuget --name mynuget`
     3. `dotnet nuget push out/*.nupkg --source mynuget`

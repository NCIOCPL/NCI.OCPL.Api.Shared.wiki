# Consuming these packages

In order to consume these packages, you must configure the .Net SDK to retrieve NuGet packages from GitHub.

**NOTE:** As of version 3, we are using [version 8.0 of the .Net SDK](https://dotnet.microsoft.com/download/dotnet/8.0). This is subject to change.

1. On GitHub, create a [Personal Access Token](https://github.com/settings/tokens/) with a descriptive name such as "Retrieve NuGet Packages."
2. Assign the token the `packages:read` scope and save it.
3. Copy the token's value.
4. From the command prompt, and outside any .Net project's directory tree, run the following command (all one line), substituting your username and the token value:
    ```bash
    dotnet nuget add source https://nuget.pkg.github.com/nciocpl/index.json --name github --username <YOUR_GITHUB_USERNAME> --password <THE_TOKEN_VALUE> --store-password-in-clear-text
    ```
## Terminology

- **Release branch** -- this is the branch for the final testing.  Any last-minute bug-fixes go here.  (e.g. `release/v1.2.3`)
- **Version branch** -- this is the "current release" branch (e.g. `v2.x`), equivalent to a `main` on the repository for a standalone deliverable.  (See also [Branching Strategy](Branching-Strategy))

## Steps

> [!IMPORTANT]
> Before starting this process, be certain the version number has been incremented in both `NCI.OCPL.Api.Common.csproj` and `NCI.OCPL.Api.Common.Testing.csproj`,  If the version number is not incremented, the build will fail.

1. Get the commit hash from the tip revision of the release branch.
2. Go to an empty directory somewhere on your local computer
3. `git clone https://github.com/NCIOCPL/NCI.OCPL.Api.Shared`
4. `cd NCI.OCPL.Api.Shared`
5. `hub release create -t <COMMIT_HASH> -m "<VERSION> Release" <VERSION>`
   - Where <COMMIT_HASH> is the hash from step 1, and <VERSION> is the same as the release tag (e.g. v1.1.0)
6. Merge commit to the version branch (e.g. `v2.x`):
   1. `git checkout <VERSION_BRANCH>`
      - **note:** If this is a _new_ version branch (e.g. `v4.x`), you'll need to create it, tracking against the origin's copy of `<VERSION_BRANCH>`.  e.g.
        ```
        git checkout -b v4.x --track origin/release/v4.0.0`
        ```
   2. `git merge --no-ff <COMMIT_HASH> -m 'Release <VERSION>'`
   3. `git push`
      ```
      # example
      git checkout v2.x
      git merge --no-ff f0d96b7313c739a1ee4aa138a6a6dcc2780a4d59 -m 'Release 2.1.2'
      git push
      ```
7. Merge commit to `develop`:
   1. `git checkout <VERSION_BRANCH>`
   2. `git merge --no-ff <COMMIT_HASH> -m 'Release <VERSION>'`
   3. `git push`
      ```
      # example
      git checkout develop
      git merge --no-ff f0d96b7313c739a1ee4aa138a6a6dcc2780a4d59 -m 'Merge release 2.1.2 to develop'
      git push
      ```

  
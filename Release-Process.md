## Terminology

- **Release branch** -- this is the branch for the final testing.  Any last-minute bug-fixes go here.  (e.g. `release/v1.2.3`)
- **Version branch** -- this is the "current release" branch (e.g. `v2.x`), equivalent to a `main` on the repository for a standalone deliverable.  (See also [Branching Strategy](Branching-Strategy))

## Steps

1. Get the commit hash from the tip revision of the release branch.
1. Go to an empty directory somewhere on your local computer
1. `git clone https://github.com/NCIOCPL/NCI.OCPL.Api.Shared`
1. `cd NCI.OCPL.Api.Shared`
1. `hub release create -t <COMMIT_HASH> -m "<VERSION> Release" <VERSION>
   - Where <COMMIT_HASH> is the hash from step 1, and <VERSION> is the same as the release tag (e.g. v1.1.0)
1. Merge commit to the version branch
  
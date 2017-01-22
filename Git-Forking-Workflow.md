# Git Forking Workflow

The main advantage of the forking workflow is to keep the main repo safe and clean. Safe as direct pushes to the main repo are disallowed. Only pull requests can be merged by team members into the main repo. Clean as the main repo keeps only a single-thread of history on the master branch free of noises.

Typically the main repo hooks up directly to **deployments**. On the main repo, the following are expected:

1. Th master branch
2. Release tags (and/or a release branch)
3. Patches

Whereas a fork focuses on **development**:

1. Master branch in sync with that of the main repo
2. Dev (or feature) branches

### Setup

##### Make the default permission READ for the organization

This is optional. On the organization's page, choose the "Settings" tab, then "Member privileges". Set the default repository permission to "Read".

##### Restrict who can push to the branch

On the repo's page, click "Settings", then "Branches". Choose the (master) branch to protect. Check "Restrict who can push to this branch".

### Development

##### Sync with the main repo

1. `git checkout master` -- check out the local master branch
2. `git pull --rebase main master` -- update the local master branch with that of the main repo, rebase to avoid a merge commit which is unnecessary
3. `git push origin master` -- update the fork's master branch

##### Develop on a dev branch

Note always create a new branch for new development work. The main may rewrite history, for example, by squash merging. The new branch is always merged into the main' master by pull requests. It can be deleted after the work is done (merged).

1. `git checkout -b dev` -- create a new dev branch of the local master and check it out
2. Development work
3. Send out a pull request on this dev branch
4. More development work
5. Can be deleted after the pull request is merged and eventually deployed
  1. `git checkout master`
  2. `git branch -d dev`
  3. `git push origin :dev`

### Release

The idea is that the master branch is hooked to the integration stack. Commits to the master branch are automatically deployed to the integration stack and are continuously tested.

Whereas the release branch is hooked to the staging stack. Specific commits on the master branch are hand-picked to merge into the release branch. They are automatically deployed to the staging stack as release candidates.

Merging to release is fast-forward only `git merge --ff-only <commit>`.

A release branch makes it easier to receive hot patches. Patch is made on the release branch and merged back to the master branch.

### Resources

1. [git-merge](https://git-scm.com/docs/git-merge) -- must read
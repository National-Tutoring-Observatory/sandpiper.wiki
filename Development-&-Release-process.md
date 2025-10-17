# Overview

This documents details how an engineer works to tackle an issue or add a feature to this repo. We cover how to write an issue, how to assign an issue and create a branch for it, then how to commit, merge and release the code to production. This also includes how we should be using semantic versioning for our releases.

## Issue and Branch management

We always work from an issue on the pipeline repo. This can be a bug fix, enhancement or larger epic. Once you have an issue number, we create a branch formed from the issue number, for example: `issue/#82` will be associated to issue [#82](https://github.com/National-Tutoring-Observatory/pipeline/issues/82). This is branched directly from the main branch.

Keep these branches open for a short period of time and try to keep your changes to the smallest code change as possible. Take this epic issue for example: [#525](https://github.com/National-Tutoring-Observatory/pipeline/issues/525) - We don't directly work on the epic issue branch, instead we focus on the sub issues which are small and quick to merge. Try to break down your tasks to small micro changes where possible and release behind a feature flag.

Code commits are pushed to the issue branch. Once you are ready to pull request these changes, create a pull request against the main branch with the body stating which issues you have fixed. For example, `fixes #82`. Have this reviewed and when merged. The `fixes` key word in the body of the pull request will automatically close the issue.

## Release and Deployment

Once we are ready to release code to production we trigger the `Build and Push to ECR (manual)` action. This pushes our code into our AWS container registry. Once this is done we need to `Force new deployment` from our AWS console.

More information on semantic versioning is coming but our aim is to release versions based upon this discussion: [#416](https://github.com/National-Tutoring-Observatory/pipeline/issues/416)

Our approach for versioning follows the Semantic Versioning approach in the format of MAJOR.MINOR.PATCH.

- MAJOR: This number is incremented when we make incompatible changes. A change here means that users will have to modify their code to use the new version, as things they relied on have been changed or removed.

- MINOR: This number is incremented when we add new functionality in a backward-compatible way. Users can upgrade to this new version without their existing code breaking, but they'll get access to new features.

- PATCH: This number is incremented for backward-compatible bug fixes. These are small, non-breaking changes that fix an issue without adding new features. Users can upgrade to this version with confidence, knowing it only contains bug fixes.
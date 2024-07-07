## Branch naming convention

The following items summarize the meaning and convention for current and future branches of this repository:

**Long-term** branches:
- `master` branch, for a stable ("integration") version. This branch should always have a working in the most recent Pharo version.
- `dev` branch, for development and where Pull Requests are merged.
- `Pharo12` branch, more conservative than `master`, is the branch that's loaded from Pharo IDE -> World Menu -> Library -> Load Toplo and Bloc.

**Short-term** branches:
- CamelCased named branches, for features.
- Iceberg-style issue-fix branch names.

**Release tags**: We use the regular semantic versioning convention for naming them, but using the "v" prefix.

## Other guidelines

When a short-term branch is ready for review, developers will create PRs to `dev` branch. The integrators or main developers will have the responsibility to push the new changes to `master` and `Pharo12` when they show to be stable enough.

Other projects that depend on this repository should point to release tags when possible, or `master` branches otherwise.

We need to have repeatable builds for released versions. Then, our released version must only refer to fixed versions of our dependencies. A fixed reference is either a git tag, or a git commit id. But the latter is only a last resource; only if it is too hard to create a tag in the other repository, because we cannot control).
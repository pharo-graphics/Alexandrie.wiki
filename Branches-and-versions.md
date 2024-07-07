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

## Guidelines

**Contributions**. When a short-term branch is ready for review, developers will create PRs to `dev` branch. The integrators or main developers have the responsibility to review, accept or reject it. When they consider `dev` is stable enough, the integrators will promote the new changes onto `master` or `Pharo12`.

**Releases**. We need to have repeatable builds for released versions. Then, our released version must only refer to fixed versions of our dependencies. A fixed reference is either a git tag, or a git commit id. But the latter is only a last resource; only if it is too hard to create a tag in the other repository, because we cannot control).

**Users**. Other projects that depend on this repository should point to released tags when possible, or `master` otherwise.
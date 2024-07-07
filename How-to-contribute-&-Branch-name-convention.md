## Branch naming convention

Long term branches:
- "master" branch, for a stable ("integration") version. This branch should always have a working in the most recent Pharo version.
- "dev" branch, for development and where Pull Requests are merged.
- "Pharo12" branch, more conservative than "master", is the branch that's loaded from Pharo IDE -> World Menu -> Library -> Load Toplo and Bloc.

Short-term branches:
- CamelCased named branches, for features.
- Iceberg-style issue-fix branch names.

Release tags: We use the regular semantic versioning convention for naming them, but using the "v" prefix.

## Other guidelines

When a feature is stable and ready to be integrated, developers will do a PR to the integration branch (or integrations branches, if it affect many versions). The integrator or main developer will merge the PR if it is ready. It is responsibility of the developer of the feature to keep it updated or to fix problems that don't allow integration.

Documentation for newcomers should always point to tagged versions. The idea is to give newcomers an stable version; they can point to integration branch, but it should recommend the users to use released tags. The idea is that the documentation is aligned with the version that is documenting.

Projects using it as dependendency should point to tagged versions when possible. If there is a strong dependency between projects, dependant projects should point to integration branches. Avoid depending on development branches.

A released tagged version should never depend on integration or development branches. It should depends on tagged versions or at least in well known commit ids (if it is impossible to create a tag, because we cannot control the other repository, use a commitish). We need to have repeteable builds for released versions.
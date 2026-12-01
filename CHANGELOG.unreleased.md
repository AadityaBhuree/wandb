# Unreleased changes

Add here any changes made in a PR that are relevant to end users. Allowed
sections:

- Added - for new features.
- Changed - for changes in existing functionality.
- Deprecated - for soon-to-be removed features.
- Removed - for now removed features.
- Fixed - for any bug fixes.
- Security - in case of vulnerabilities.

Section headings should be at level 3 (e.g. `### Added`).

## Unreleased

### Added

- CES-backed `EvalTable` input and output columns support HTML, Bokeh, Object3D point clouds, and PDB and CIF molecules (@domphan-wandb in https://github.com/wandb/wandb/pull/13444)

- `EvalTable` takes `key_column`, which names a column that identifies each row's example, so that eval comparisons match rows by its values instead of by their inputs or position (@kelu-wandb in https://github.com/wandb/wandb/pull/13382)

### Changed

- `wandb.Api().artifact(...)` now defers fetching an artifact's collection membership aliases until `Artifact.aliases` is accessed, then fetches them in 1,000-alias pages (@ibindlish in https://github.com/wandb/wandb/pull/13183)

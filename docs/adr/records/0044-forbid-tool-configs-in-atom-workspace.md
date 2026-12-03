---
id: FY-0044
title: Forbid configuration files of atom tools in atom-workspace
status: accepted
date: 2026-12-02
supersedes: []
superseded_by: []
related:
  [
    FY-0002,
    FY-0017,
    FY-0019,
    FY-0024,
    FY-0034,
    FY-0035,
    FY-0037,
    FY-0038,
    FY-0040,
  ]
affects:
  [
    "lib-atom:nix/**",
    "atom-*:nix/**",
    "atom-*:README.md",
    "atom-*:dev/**",
    "workflow-check:.github/**",
    "workflow-check:docs/adr/**",
    "*:flake.nix",
    "*:dev/flake.nix",
    "*:.github/workflows/test.yaml",
  ]
review_by:
---

## Context

[FY-0037](0037-atoms-ship-default-configs-that-projects-replace.md) lets
consumers replace an atom tool's default configuration with a file at the tool's
standard root path, while forbidding flakeyard's own repositories from keeping
such files so that every repository of the organization shares one configuration
per tool. To enforce that rule, FY-0037 required `workflow-check` to offer an
opt-in check (`forbid-tool-configs`, designed in [workflow-check
ADR-0005][workflow-check-adr-0005]) that checks the repository through the
GitHub Contents API against a list of paths kept in
`.github/actions/tool-configs/scripts/step/paths.txt`.

Operating this check across the released atoms exposed three structural flaws
before `workflow-check` reaches `v1.0.0`:

- **Concern boundary ([FY-0002](0002-one-repository-per-concern.md)).**
  `workflow-check` is a generic CI workflow. Embedding every atom tool's
  configuration filenames inside `workflow-check` couples the workflow to every
  domain atom and makes `workflow-check` check paths of tools a repository does
  not even import.
- **Single source of truth
  ([FY-0035](0035-extract-logic-that-has-two-users.md)).** `paths.txt`
  duplicates the configuration and ignore paths already encoded in `lib-atom`
  and each domain atom. The copy has already drifted: after `atom-data-formats`
  was released, its paths were still absent from `paths.txt`.
- **Semantic versioning trap ([FY-0024](0024-versioning-and-support.md)).**
  Under FY-0024, a rule that can fail a previously passing project must ship
  disabled in a minor release and be enabled only in a major release. Once
  `workflow-check` releases `v1.0.0`, every new atom or tool path added to
  `paths.txt` would tighten `forbid-tool-configs` for existing callers, forcing
  a major release of `workflow-check` for each new atom or breaking FY-0024.

In addition, checking tool configurations in `workflow-check` runs only on
GitHub Actions through the Contents API and gives no feedback during local
`nix flake check` runs in the dev container.

Each domain atom already owns the exact list of standard, unsupported and ignore
paths of its tools (FY-0037,
[FY-0040](0040-share-code-through-lib-repositories.md)), and
[FY-0017](0017-atom-contract.md) already gives atoms a zero-coupling metadata
channel into `atom-workspace` via `passthru.flakeyard` on
`devShells.flakeyard-<atom>`.

## Decision

Move enforcement of forbidden tool configuration files out of `workflow-check`
and into Nix: `lib-atom`, the domain atoms and `atom-workspace`. Remove
`forbid-tool-configs` and `.github/actions/tool-configs/` (including
`paths.txt`) from `workflow-check` before its `v1.0.0` release.

### Path lists in `lib-atom`

`lib-atom`'s configuration helper (`nix/config.nix`) gains an optional argument
`ignores ? [ ]` listing the tool's ignore files relative to the project root,
which FY-0037 treats as configuration files. Alongside `file` and `errors`, it
returns `paths`: the deduplicated list of relative paths formed from:

- `names` (the standard paths that replace the default);
- every string element of `unsupported` (dedicated files the atom refuses
  unconditionally, excluding attribute-set entries with a `when` predicate such
  as `package.json` or `pyproject.toml`, which are shared project files);
- `ignores`.

`lib-atom`'s prettier helper (`nix/prettier.nix`) exposes
`ignores = [ ".prettierignore" ]` alongside `names` and `unsupported`, so
`atom-markdown` and `atom-data-formats` share one definition.

### Metadata channel on domain atoms

Each domain atom exports `passthru.flakeyard.toolConfigs` &mdash; a list of
paths relative to the project root &mdash; on its `devShells.flakeyard-<atom>`,
reusing the same zero-coupling channel as `passthru.flakeyard.env` (FY-0017).

The list is derived from `lib-atom`'s `paths` output and any tool-specific
configuration paths that the atom handles outside `config` (such as
`shellcheck`'s `.shellcheckrc` and `shellcheckrc`), never maintained as a second
handwritten list (FY-0035). Atoms whose tools have no configuration files, as
well as `devShells.flakeyard-project`, may omit `passthru.flakeyard.toolConfigs`
or set it to `[ ]`. `.editorconfig` is never included because it belongs to the
project (FY-0037).

### Workspace option and check

`atom-workspace` declares the top-level boolean option
`workspace.forbidToolConfigs`, with default `false`. Like `workspace.generated`
([atom-workspace ADR-0001][atom-workspace-adr-0001]), it is a top-level option
rather than a `perSystem` option because a project's files do not depend on the
system. The default is `false` so that consumers outside flakeyard may replace
atom defaults without opting out (FY-0037).

- When `workspace.forbidToolConfigs` is `false`, `checks.workspace-tool-configs`
  is not defined.
- When `workspace.forbidToolConfigs` is `true`, `atom-workspace` collects and
  deduplicates `passthru.flakeyard.toolConfigs` across every
  `devShells.flakeyard-*` fragment (the same fragments joined into
  `devShells.default`), tests each path against the project's source
  (`self.outPath`, tracked files only) at evaluation time with
  `builtins.pathExists`, and defines `checks.workspace-tool-configs`:
  - **Clean repository.** When none of the collected paths exists,
    `checks.workspace-tool-configs` is a constant empty substitutable
    derivation. Because it does not reference `self.outPath`, unrelated edits do
    not invalidate it and `nix flake check` substitutes it
    ([FY-0019](0019-binary-cache.md)).
  - **Forbidden file present.** When one or more collected paths exist,
    `checks.workspace-tool-configs` is a failing derivation &mdash; not an
    evaluation error, so other checks in `nix flake check` still evaluate and
    run &mdash; whose output lists every found path and instructs the author to
    delete the file and use the tool's inline comment syntax for exceptions
    where supported.

### flakeyard's repositories

Every flakeyard repository with a flake sets
`workspace.forbidToolConfigs = true;` in its flake (its root `flake.nix`, or
`dev/flake.nix` where the root flake is consumed by others, per
[FY-0038](0038-roll-out-the-atoms.md)) and lists `"workspace-tool-configs"` in
`expect-checks` of `workflow-check`
([FY-0034](0034-check-every-repository-with-workflow-check.md)).

`image-devcontainer` sets `workspace.forbidToolConfigs = true;` in its
`flake.nix` and runs `checks.workspace-tool-configs` through `nix flake check`
in its own `image` job, keeping an empty `flake` and no `expect-checks` in
`workflow-check`, as FY-0038 specifies.

### Rollout and removal from `workflow-check`

1. Release `lib-atom` with `ignores` and `paths`.
2. Release `atom-workspace` with `workspace.forbidToolConfigs` and
   `checks.workspace-tool-configs` (recording the product design in
   `atom-workspace` ADRs), and release the domain atoms with
   `passthru.flakeyard.toolConfigs`.
3. Enable `workspace.forbidToolConfigs = true;` and add
   `"workspace-tool-configs"` to `expect-checks` (except `image-devcontainer`)
   across flakeyard's repositories, removing `forbid-tool-configs: true` from
   their `test.yaml`.
4. Remove `forbid-tool-configs` and `.github/actions/tool-configs/` from
   `workflow-check` before `v1.0.0`, amending [workflow-check
   ADR-0005][workflow-check-adr-0005] in `workflow-check`.

### Amendments

This decision amends [FY-0017](0017-atom-contract.md) and
[FY-0037](0037-atoms-ship-default-configs-that-projects-replace.md); the rest of
each record stays in force.

- **FY-0017.** Alongside `passthru.flakeyard.env`, a `devShells.flakeyard-*`
  fragment may export `passthru.flakeyard.toolConfigs`, a list of paths relative
  to the project root. `atom-workspace` owns the top-level option
  `workspace.forbidToolConfigs` (default `false`) and, when enabled,
  `checks.workspace-tool-configs`.
- **FY-0037.** The check that fails flakeyard's repositories on configuration
  files of atom tools moves from `workflow-check` to `atom-workspace`. The
  constraint that `workflow-check` offers that check and flakeyard's
  repositories switch it on is replaced by the constraints below.

## Constraints

- `lib-atom`'s configuration helper (`nix/config.nix`) MUST accept
  `ignores ? [ ]` and MUST return `paths` containing its `names`, the string
  elements of `unsupported` and `ignores`, without duplicates and without shared
  project files that use predicate entries. `nix/prettier.nix` MUST expose
  prettier's ignore file(s) alongside `names` and `unsupported`.
- Every domain atom whose tools read configuration or ignore files MUST export
  those relative paths on `devShells.flakeyard-<atom>` as
  `passthru.flakeyard.toolConfigs`, derived from the same definitions used to
  configure the tools and MUST NOT include `.editorconfig`.
- `atom-workspace` MUST declare the top-level boolean option
  `workspace.forbidToolConfigs` with default `false`.
- When `workspace.forbidToolConfigs` is `false`, `atom-workspace` MUST NOT
  define `checks.workspace-tool-configs`.
- When `workspace.forbidToolConfigs` is `true`, `atom-workspace` MUST collect
  and deduplicate `passthru.flakeyard.toolConfigs` from every
  `devShells.flakeyard-*` fragment and MUST define
  `checks.workspace-tool-configs`:
  - when no collected path exists in the project's source, the check MUST be a
    constant empty substitutable derivation that does not depend on the project
    source;
  - when one or more collected paths exist, the check MUST fail at build time
    (not evaluation time) with a message that lists every found path and states
    the inline-comment alternative.
- Every flakeyard repository with a flake MUST set
  `workspace.forbidToolConfigs = true;` and, except `image-devcontainer`, MUST
  list `"workspace-tool-configs"` in `expect-checks` of `workflow-check`.
  `image-devcontainer` MUST check it through `nix flake check` in its `image`
  job (FY-0038).
- `workflow-check` MUST remove the `forbid-tool-configs` input and
  `.github/actions/tool-configs/` before releasing `v1.0.0`.

## Consequences

- (+) Each atom is the single source of truth for its tools' configuration and
  ignore paths; no list in `workflow-check` can drift behind released atoms.
- (+) `workflow-check` no longer depends on domain atoms and avoids the FY-0024
  semantic versioning trap once it releases `v1.0.0`.
- (+) A repository forbids only configuration files of the atoms it actually
  imports.
- (+) Developers catch forbidden configuration files locally with
  `nix flake check` before pushing, and clean repositories keep a constant
  substitutable check derivation.
- (+) Listing `"workspace-tool-configs"` in `expect-checks` makes disabling
  `workspace.forbidToolConfigs` visible in both `flake.nix` and `test.yaml`.
- (−) Untracked configuration files are invisible to Nix flake evaluation and
  are caught only once staged or committed, matching FY-0037's existing model.
- (−) Shared project files that configure a tool via a key or table (such as
  `package.json` or `pyproject.toml`) are checked only by the owning atom's
  existing `unsupported` evaluation checks, not as whole forbidden files.
- (±) Repositories without `atom-workspace` cannot enable this check; every
  flakeyard repository with atoms already imports `atom-workspace` (FY-0038).

## Alternatives considered

- **Keep `forbid-tool-configs` and `paths.txt` in `workflow-check`.** Violates
  FY-0002 (couples generic CI to every atom), duplicates path lists (FY-0035)
  and forces major releases of `workflow-check` whenever a new atom adds paths
  after `v1.0.0` (FY-0024).
- **Fail at evaluation time instead of building a failing check derivation.**
  Aborts `nix flake check` before any other check evaluates or runs, hiding
  other failures in the same pull request, and leaves no check name for
  `expect-checks`.
- **A separate `forbidToolConfigs` option on every domain atom.** Repeats the
  option and check logic in every atom (FY-0035) and forces each repository to
  enable the same setting once per atom.
- **Let `atom-workspace` read `self.outPath` inside the check derivation.** Ties
  `checks.workspace-tool-configs` to the whole source tree so every commit
  rebuilds it, losing substitutability (FY-0019).

[atom-workspace-adr-0001]:
  https://github.com/flakeyard/atom-workspace/blob/main/docs/adr/records/0001-join-the-atoms-into-one-shell-hooks-and-formatter.md
[workflow-check-adr-0005]:
  https://github.com/flakeyard/workflow-check/blob/main/docs/adr/records/0005-override-inputs-on-a-schedule-and-forbid-configuration-files.md

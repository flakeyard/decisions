# ADR index

> Generated from frontmatter. Do not edit by hand.

## Proposed (0)

_None._

## Accepted (30)

- [FY-0001](records/0001-record-decisions.md) Record architecture decisions of
  the organization (2026-10-21)
- [FY-0002](records/0002-one-repository-per-concern.md) Split the product into
  one repository per concern (2026-10-22)
- [FY-0003](records/0003-repository-naming.md) Name repositories by delivery
  mechanism (2026-10-22)
- [FY-0007](records/0007-branching-and-releases.md) Branching and releases
  (2026-10-22)
- [FY-0009](records/0009-ci-on-runners.md) Run CI on hosted runners (2026-10-22)
- [FY-0011](records/0011-settings-as-code.md) Keep organization settings as code
  (2026-10-22)
- [FY-0012](records/0012-develop-in-container.md) Develop every repository in
  the dev container (2026-10-22)
- [FY-0013](records/0013-licenses.md) License code, generated files and texts
  (2026-10-22)
- [FY-0015](records/0015-documentation-rules.md) Documentation rules
  (2026-10-22)
- [FY-0016](records/0016-pin-form.md) Pin form for flake inputs (2026-10-22)
- [FY-0017](records/0017-atom-contract.md) Atom layout and composition contract
  (2026-10-22; supersedes FY-0004)
- [FY-0019](records/0019-binary-cache.md) Binary cache (2026-10-22; review by
  2027-10-22)
- [FY-0022](records/0022-bootstrap.md) Bootstrap order and temporary exceptions
  (2026-10-28; review by 2027-04-30)
- [FY-0024](records/0024-versioning-and-support.md) Versioning and support
  policy (2026-10-28; supersedes FY-0006)
- [FY-0028](records/0028-supply-chain.md) Secure the supply chain (2026-11-02;
  supersedes FY-0018)
- [FY-0029](records/0029-renovate-mend.md) Run Renovate as the Mend-hosted app
  (2026-11-02)
- [FY-0030](records/0030-actions-workflows-and-release-bot.md) Deliver actions
  and workflows with a gated release bot (2026-11-02; supersedes FY-0020,
  FY-0021)
- [FY-0032](records/0032-publish-images-behind-an-approval.md) Publish images
  behind an approval (2026-11-03; supersedes FY-0027)
- [FY-0033](records/0033-custody-of-the-release-bot-key-and-audit-of-releases.md)
  Custody of the release bot key and audit of releases (2026-11-03)
- [FY-0034](records/0034-check-every-repository-with-workflow-check.md) Check
  every repository with workflow-check and workflow-scorecard (2026-11-05;
  supersedes FY-0031)
- [FY-0035](records/0035-extract-logic-that-has-two-users.md) Extract logic that
  has two users (2026-11-07)
- [FY-0036](records/0036-check-the-end-of-life-of-nixpkgs-in-flake-lock.md)
  Check the end of life of nixpkgs in flake.lock (2026-11-07; supersedes
  FY-0026)
- [FY-0037](records/0037-atoms-ship-default-configs-that-projects-replace.md)
  Atoms ship default configs that projects replace (2026-11-12)
- [FY-0038](records/0038-roll-out-the-atoms.md) Roll out the atoms (2026-11-12)
- [FY-0039](records/0039-reach-repository-files-in-nix-from-one-root.md) Reach
  repository files in Nix from one root (2026-11-12)
- [FY-0040](records/0040-share-code-through-lib-repositories.md) Share code
  through lib- repositories (2026-11-16)
- [FY-0041](records/0041-merge-through-the-merge-queue.md) Merge through the
  merge queue (2026-11-22)
- [FY-0042](records/0042-set-up-the-dev-container-with-one-command-and-keep-worktrees-inside-it.md)
  Set up the dev container with one command and keep worktrees inside it
  (2026-11-23)
- [FY-0043](records/0043-queue-a-release-pull-request-behind-commits-that-release-nothing.md)
  Queue a release pull request behind commits that release nothing (2026-11-24)
- [FY-0044](records/0044-forbid-tool-configs-in-atom-workspace.md) Forbid
  configuration files of atom tools in atom-workspace (2026-12-02)

## Rejected (0)

_None._

## Superseded (12)

- [FY-0004](records/0004-atom-contract.md) Atom layout and composition contract
  (2026-10-22; superseded by FY-0017)
- [FY-0006](records/0006-versioning-and-support.md) Versioning and support
  policy (2026-10-22; superseded by FY-0024)
- [FY-0008](records/0008-actions-and-workflows.md) Deliver actions and reusable
  workflows (2026-10-22; superseded by FY-0020)
- [FY-0010](records/0010-release-bot.md) Release bot as a GitHub App
  (2026-10-22; superseded by FY-0021)
- [FY-0014](records/0014-supply-chain.md) Secure the supply chain (2026-10-22;
  superseded by FY-0018)
- [FY-0018](records/0018-supply-chain.md) Secure the supply chain (2026-10-22;
  supersedes FY-0014; superseded by FY-0028)
- [FY-0020](records/0020-actions-and-workflows.md) Deliver actions and reusable
  workflows (2026-10-28; supersedes FY-0008; superseded by FY-0030)
- [FY-0021](records/0021-release-bot.md) Release bot as a GitHub App
  (2026-10-28; supersedes FY-0010; superseded by FY-0030)
- [FY-0025](records/0025-publish-image.md) Publish the dev container image
  (2026-10-28; superseded by FY-0027)
- [FY-0026](records/0026-stable-nixpkgs.md) Follow a stable nixpkgs release
  (2026-10-29; superseded by FY-0036)
- [FY-0027](records/0027-publish-image.md) Publish the dev container image
  (2026-10-29; supersedes FY-0025; superseded by FY-0032)
- [FY-0031](records/0031-check-pull-requests-and-pushes-with-workflow-check.md)
  Check pull requests and pushes with workflow-check (2026-11-02; superseded by
  FY-0034)

## Deprecated (2)

- [FY-0005](records/0005-dev-container-image.md) Dev container image
  (2026-10-22)
- [FY-0023](records/0023-setup-nix.md) Set up Nix on CI runners (2026-10-28)

# bug-free-happiness — Specification

bug-free-happiness defines the quality phase that every
Flywheel-managed repository shares: the check names a branch ruleset
requires, how a repository produces them, and the ruleset set that
requires them. It also publishes the stack-specific workflows that
implement the correctness class.

The governance-document schema this repository once planned to hold
lives in symphonize's notation plugin (symphonize SPEC, "Plugin
decomposition").

## Problem §spec:problem
*Status: in progress*

One maintainer runs many repositories across a user account and
several organizations. Each repository's rulesets were copied by hand
from another's, and they drift:

- Required check lists differ between repositories, so the same change
  passes the gate in one and not in another.
- A ruleset that requires a check name no workflow in the repository
  emits blocks every pull request indefinitely. The check stays
  `Expected`, and nothing reports why.
- A required check pinned to one GitHub App rejects the same check
  posted by the workflow token. Flywheel posts it that way on
  Dependabot pull requests that cannot read the App key, so those pull
  requests never merge.
- Build and test jobs that are not required checks do not gate native
  auto-merge. A pull request whose build fails merges anyway.
- Each repository's quality workflow was copied from another's and then
  edited. A fix learned in one repository, such as a job timeout or a
  concurrency group, reaches the others only when someone copies it by
  hand, so the workflows drift the way the rulesets did.
- Hosted runner time is billed per job, rounded up to a whole minute.
  Quality workflows built from many short jobs bill several times the
  time they run.

The system shall let one ruleset set apply to every adopting repository
unchanged, except for the owner's Flywheel App. Repositories differ
only in what runs behind a fixed set of check names.

## Pipeline phases §spec:pipeline-phases
*Status: in progress*

A change moves through four phases:

1. **Quality** — runs on the pull request and in the merge queue.
   Branch rulesets gate merging on it.
2. **Release** — Flywheel cuts the version after merge.
3. **Build** — produces artifacts from the release.
4. **Publish** — distributes them.

This contract covers the quality phase. Build and publish run after
merge, where a branch ruleset has no pull request to block. Flywheel's
optional release gate can require heavier checks on production
branches; those checks follow the naming in §spec:quality-classes.

A compile or container build that runs on the pull request to prove
the change sound belongs to quality, not build.

**Why not Flywheel:** Flywheel excludes quality-check execution and
quality workflow templates from its scope (Flywheel non-goal NG1). The
quality phase needs an owner outside it.

## Architecture §spec:architecture
*Status: in progress*

This repository's code is check logic and the wiring that runs it. The
check logic lives in scripts: `bfh-check`, the Flutter check script, and
the `check` steps of `security.yml`. Reusable workflows and a composite
action supply runners, toolchains, tokens and inputs to those scripts.

| Principle | Mechanism | Enforcement |
| --- | --- | --- |
| 1. Policy apart from mechanism | Check logic in scripts; workflows only provision and call them | Review |
| 2. Dependencies point at what changes least | Workflows depend on the scripts, never the reverse; adopters depend on pinned SHAs | Review; pin-shape check on adopters |
| 3. Explicit, replaceable boundaries | Each external tool is invoked through its CLI at one pinned version | Fixture self-tests substitute a fixture project for the adopter |
| 4. Side effects at the edges | Each check's outcome is decided from tool exit codes and output in one final step | Fixture self-tests |
| 5. Explicit domain | Check names and class names are fixed vocabularies (§spec:quality-classes) | Review |
| 6. One source of truth | Tool versions live once, in `.github/tools/python/` and each project's `.fvmrc` | Review |
| 7. Group by reason to change | One workflow per stack and per class | Review |
| 8. Explicit wiring | Inputs and secrets pass explicitly at every call; no module state | Review |

Entry points are the reusable workflows, the composite action and the
`bfh-check` command. External systems are the GitHub Actions runner and
API, Flywheel's `classify` action, symphonize's governance lint, and the
language toolchains. The fixture projects under `tests/fixtures/` stand
in for an adopter: each self-test runs a check against a fixture and
compares the outcome with the one the fixture expects.

actionlint is the one checker, run by `quality.yml`. No check keeps a
baseline of known violations.

**Recorded gaps:**

- `bfh-check` is not linted or type-checked in CI. The repository's own
  Python escapes the gate it publishes, so a type error there reaches
  adopters' developers first.
- The Python check sequence is written twice, as the steps of
  `python-correctness.yml` and as `bfh-check`. The `bfh-check` fixture
  job catches a divergence in outcomes, but a step added to one is not
  added to the other.
- The fixture harness that compares a check's outcome with a fixture's
  expectation is copied between the Dependabot and pin-shape fixture
  jobs, so a fix to one leaves the other behind.

## Quality classes §spec:quality-classes
*Status: in progress*

Every required quality check is named `quality / <class>`. The ruleset
template (§spec:ruleset-template) requires two classes:

- `quality / governance` — governance documents conform to the notation
  schema, and markdown lints clean.
- `quality / correctness` — the change builds, static analysis passes
  (linters, type checkers, shellcheck), and tests pass.

A repository may emit further classes, such as `quality / performance`,
`quality / reliability` or `quality / security`. The template shall not
require a class until every adopter can produce it with real signal.

**Why two required classes:** a required name that a repository cannot
emit blocks every pull request there. A job that passes without
checking anything clears the gate with a false signal. Detail within a
class comes from the jobs it depends on (§spec:summary-jobs), which
report individually in the checks list.

**Why a class name, not a job name:** job names change with
implementation — a matrix entry, a reusable workflow's internal job, a
renamed job. A ruleset keyed to them drifts with every such change,
which is the failure §spec:problem describes.

**Tradeoff accepted:** adding a required class later touches every
adopter twice — once to emit it, once to reapply the ruleset.

## Summary jobs §spec:summary-jobs
*Status: in progress*

An adopting repository emits each required class from exactly one
summary job whose display name is the class's check name. The summary
job shall:

- run in a workflow triggered by `pull_request`, `merge_group`, and a
  push to the default branch;
- depend on every job that implements the class;
- run whatever the outcome of those jobs;
- fail when any of those jobs failed or was cancelled;
- succeed without class work on Flywheel's release, back-merge and
  promotion commits, as Flywheel's `classify` action identifies them.

**Why always run, and fail explicitly:** GitHub treats a skipped
required check as passing. A summary job left to its default skips when
a dependency fails, and the pull request merges.

**Why `merge_group`:** in a merge queue, a required check without a
`merge_group` trigger never reports, and the queue stalls.

**Why a push to the default branch:** the Review ruleset does not
require a pull request to be up to date before merging
(§spec:ruleset-template), so two changes that pass separately can break
together once both land. Only a run on the default branch tests that
combination. The pull request run stays the gate; the default-branch
run is the cheap check behind it.

**Why summary jobs in two places:** a reusable workflow's jobs report as
`<caller job> / <called job>`, so a called workflow fixes the second half
of the check name. The quality pipeline (§spec:quality-pipeline) owns
the class names, so its summary jobs emit them for an adopter that calls
it from a job named `quality`. One call cannot include a repository's
own jobs, such as a build against a private SDK, so an adopter with jobs
of its own keeps local summary jobs that depend on them and on the stack
workflows.

**Why Flywheel's classifier:** Flywheel owns the shape of its own
commits. Matching commit messages in each repository duplicates that
knowledge and drifts when Flywheel changes it.

**Rejected — required workflows:** a ruleset can require a whole
workflow to pass, but only in an organization ruleset, which a user
account cannot have (§spec:ruleset-template).

## Quality pipeline §spec:quality-pipeline
*Status: not started*

A standard adopter's quality workflow holds its triggers, a concurrency
group (§spec:run-cost), and one job named `quality` that calls this
repository's quality pipeline with inputs. Everything else lives in the
pipeline: Flywheel's classifier, the class jobs, and the summary jobs.

- The pipeline emits `quality / governance` and `quality / correctness`,
  because its summary jobs are named `governance` and `correctness` and
  the caller's job is named `quality`.
- When the caller turns security on, the pipeline also emits
  `quality / security` from the security workflow (§spec:supply-chain).
- The caller names its stack: `python`, `flutter`, or `none`. The
  pipeline runs that stack's correctness workflow
  (§spec:stack-implementations) with the stack inputs the caller passes,
  App credentials included. `none` runs the workflow lint alone.
- The correctness class lints the caller's workflows with actionlint, as
  steps of the stack's job, once per run.
- The governance class runs symphonize's governance lint with the
  caller's README profile.
- The summary jobs meet every rule in §spec:summary-jobs.

An adopter with jobs of its own, such as a GPU test or a platform build,
keeps local summary jobs. Those depend on its own jobs and on calls to
the stack and security workflows, which carry the same cost rules and
the same workflow lint as the pipeline does.

**Why a pipeline:** copied workflows drift (§spec:problem). With the
pipeline, a fix lands once here, and each adopter takes it with the SHA
bump Dependabot already proposes. Only the caller file stays per
repository, and it differs between adopters only in its inputs.

**Why the caller keeps triggers and concurrency:** a called workflow
cannot declare the events that start its caller. Concurrency stays
beside the triggers, at the caller's workflow level, so one group
cancels the whole run. GitHub cancels the caller when a caller and the
workflow it calls share a group, so the pipeline declares none.

**Why the check names survive the call:** GitHub names a called job's
check `<caller job> / <called job>`. A caller job named `governance`
that calls symphonize's reusable lint already reports as
`governance / lint`. The ruleset template therefore needs no change for
an adopter that moves to the pipeline.

**Why workflow lint sits in the stack job:** every adopter surveyed runs
actionlint, and in a job of its own it bills a whole minute for seconds
of work (§spec:run-cost).

**Rejected — workflow templates:** an organization's starter workflows
are copied into a repository when it adopts one and never updated, which
is the drift the pipeline removes.

**Rejected — required workflows:** an organization ruleset can run a
central workflow with no file in the repository, but a user account
cannot have one (§spec:summary-jobs).

**Rejected — syncing whole files:** a tool that pushes one workflow file
into every repository overwrites each adopter's inputs or needs a merge
per repository, and it bypasses the pinned-SHA review that Dependabot
gives a reusable workflow.

**Tradeoff accepted:** each release of this repository opens one
Dependabot pull request per adopter. Flywheel's auto-merge of dependency
updates (§spec:supply-chain) lands them on a green `quality /
correctness`. The call nests two deep, caller to pipeline to stack
workflow, within GitHub's limit of ten.

## Run cost §spec:run-cost
*Status: not started*

GitHub bills hosted runner time per job, rounded up to a whole minute,
and a job left without a timeout runs for up to six hours. The quality
phase is built so that billed time tracks the time the checks run.

- Checks in one class that each take seconds run as steps of one job.
  Each step runs even when an earlier one failed, so one run reports
  every failure.
- Checks in different classes never share a job, so a failure reports
  under its own class.
- A check gets a job of its own only when it needs a different runner,
  or when it runs long enough to set the run's finish time.
- Every job this repository publishes carries a timeout. The stack
  workflows and the pipeline take a timeout input for adopters whose
  tests run long.
- The stack workflows and the pipeline take a runner input, so an
  adopter can run its checks on a self-hosted runner. Classify and the
  summary jobs stay on hosted runners, so a summary still reports when a
  self-hosted runner is offline.
- An adopter's quality workflow cancels a pull request's run when a
  newer commit supersedes it. A push to the default branch and a merge
  group run each take a group of their own and are never cancelled.

**Why merge short checks:** in one adopter, jobs ran about 1,230
minutes over four days and billed about 2,470. In another, every job
finished in under a minute, and about 360 minutes of running billed
about 1,260.

**Why a timeout on every job:** one hung job in an adopter ran to the
six-hour default and billed 360 minutes, more than its whole test suite
over the same four days.

**Why the default branch is never cancelled:** the default-branch run is
the only test of two changes combined (§spec:summary-jobs). An adopter
whose concurrency group was keyed on the ref, with cancellation always
on, cancelled each default-branch run when the next merge landed.

**Rejected — one job for every class:** it bills least, but a lint
failure would then fail governance and correctness together, and the
checks list would no longer say which class broke.

**Tradeoff accepted:** checks merged into one job run one after
another. When those checks were the run's slowest path, the run takes
longer: one adopter's correctness class went from about 40 seconds to
about 80.

### Check placement §spec:check-placement

Each check runs once for each tree it can disagree about, at the
cheapest stage that still sees its failure. A gate that an agent obeys
blocks the agent's own command. An agent acts on what that command
returns, and nothing calls it back when a later run fails. Hosted
minutes go to what a developer's machine does not reproduce: a clean
environment built from the lockfile, the tree merged with the default
branch, and other platforms.

- A commit hook checks the commit message only. CI sees only the
  pushed tip, so a test at each commit slows the author and catches
  nothing the push does not.
- When an agent pushes, an adopter's pre-push hook runs every check
  that reproduces locally. When a person pushes, it runs a check that
  takes about a second.
- An agent's tool settings refuse a push that skips git hooks, and a
  push from a clone that has not installed the adopter's hooks.
- After it pushes, an agent waits on the pull request's quality run,
  and fixes a red run before it reports the work done.
- The pull request's quality run is the authority. Each later push to
  the pull request runs it again and cancels the run it supersedes.
- The default-branch run after a merge stays. It is the only test of
  two changes combined, and the only run of a step that runs on a push
  alone.
- Flywheel's push workflow triggers only on the branches its streams
  name. Flywheel does nothing on any other branch, and each such run
  bills a minute.

**Why the gate blocks the agent's own command:** agents in two adopters
pushed and moved on without reading CI. Their red branches sat, and
each later push ran the same failing checks again.

**Why a person's hook stays fast:** a pre-push hook that takes a minute
and a half gets skipped with `--no-verify`, and a skipped gate protects
nothing.

**Why the default-branch run stays:** in one adopter, a path filter
fetched the previous commit with git only on a push to the default
branch. A change dropped that checkout's credentials. Every pull request
run passed, and every default-branch run failed.

**Rejected — a merge queue as the one run:** it replaces the pull
request run and the default-branch run with one run of the tree that
merges. GitHub offers it on private repositories only under GitHub
Enterprise Cloud.

## Stack implementations §spec:stack-implementations
*Status: in progress*

This repository publishes a reusable correctness workflow per stack:
Python, and Dart with Flutter. An adopter's `quality / correctness`
summary job depends on its stack workflow's jobs and on any jobs the
repository adds for itself. symphonize's reusable governance lint
implements `quality / governance`.

Each release of this repository is a `v<version>` tag
(§spec:release-automation). Adopters pin a commit SHA with the version
as a trailing comment, and Dependabot proposes each bump. No tag floats.

**Why a public repository:** adopters span owners, and GitHub shares a
private repository's reusable workflows only with repositories of the
same owner.

**Why separate from symphonize:** symphonize kept the governance schema
in-house because that schema is symphonize-specific (symphonize SPEC,
"Plugin decomposition"). Correctness is not: its consumers need no
symphonize governance, and it carries language toolchains that update
on their own schedules. Keeping it apart means a Flutter toolchain bump
does not cut a notation release.

**Why the implementation stays out of the ruleset:** a stack workflow
may add, rename or remove jobs without any adopter touching its
ruleset, because only the summary job's name is required.

The Python workflow runs ruff's lint and format checks, a type checker
the adopter names, and the project's tests from its locked environment.
An adopter shall type-check with pyright, the default. mypy remains
supported but deprecated: it warns on every run until its adopters move
to pyright. `none` remains only while an adopter without a checker
adopts one, and it warns on every run too. It pins ruff, pyright and mypy itself; pytest
comes from the project's lock, because the tests import the project's
dependencies. Each check runs to completion, and a final step decides
the job, so one failure does not hide another.

A project with private git dependencies names a GitHub App with Contents
read access to them. The workflow mints a read-only token from it on
each run and has git fetch the owner's github.com dependencies over
HTTPS with that token. Adopters declare those dependencies as `https://`
URLs; the workflow still rewrites `ssh://` sources for an adopter that
has not switched.

**Why HTTPS sources:** Dependabot's update job resolves and relocks the
dependencies itself, outside any workflow, so the App's token never
reaches it. It reaches an organization's private repositories through
the organization's Dependabot access grant, which works over HTTPS only,
and fails an `ssh://` source as an unreachable host. Developers fetch
the HTTPS sources with a git credential helper such as `gh auth
setup-git`, or map them back to SSH with `url.<ssh>.insteadOf`.

**Why an App token, not SSH or a personal token:** a runner has no SSH
key, and a personal access token ties an organization's CI to one
person's account. An App the organization owns mints a short-lived token
limited to the repositories it is installed on and to read access, so
CI needs no personal credential. The caller passes the App's key because
a token minted in another job cannot cross into a reusable workflow.

**Why require a type checker but not a particular one:** type errors are
correctness failures that tests miss, so `quality / correctness` without
a checker is a weaker gate than its name claims. pyright and mypy follow
the same typing specification and agree on ordinary code; they differ in
speed, in how much unannotated code they check, and in mypy's plugins,
which suit some frameworks. Strictness stays each adopter's choice.

**Why prefer pyright and deprecate mypy:** adopters chose between the two
case by case, so their suppressions, configuration and habits diverged
for no gain. pyright is the majority, it checks unannotated code, and it
is the engine behind the editor most adopters use, so CI reports what
the editor shows. mypy's plugins suit frameworks these adopters do not
use. A warning, not a failure, moves the mypy adopters without breaking
their builds. **Tradeoff accepted:** a migration brings a round of new
findings, because pyright checks code mypy skips.

**Why a checker joins only with a stable release and an adopter:** each
accepted checker costs a central pin, a self-test fixture and upkeep.
A beta checker can change behavior on any release, which defeats a
pinned gate, and a checker no adopter runs is cost without benefit.

**Why pin the lint tools centrally:** a ruff or pyright release brings
new findings that need code edits, and every adopter carried its own
pin, so one tool release meant one bump per adopter. The pins live in
a uv project at `.github/tools/python/`, which the workflow reads from
its own commit, so a caller gets the versions its pinned SHA was tested
with. Dependabot proposes each tool bump there, the self-test gates it,
and adopters take it with the SHA bump Dependabot already proposes. An
adopter's dev group therefore carries no ruff, pyright or mypy of its
own.

**Why a local command from the same project:** an adopter that pins its
own lint tools to run them locally rebuilds the per-adopter pins and
bumps the shared workflow exists to remove, and its pins drift from
CI's. The tools project packages `bfh-check`, which runs the workflow's
steps with the workflow's versions, read from the same dependencies, so
a local run agrees with CI by construction. **Tradeoff accepted:** a
developer runs the release their `quality.yml` pins by naming it in the
command; a newer one may report what that CI run does not.

**Why the self-test names the failing step:** a call that fails leaves
a failed job in every run and marks each pull request unstable. The
workflow's test-only `expect` input names the one check a fixture
should fail, so every self-test call passes when the workflow behaves,
and a wrong outcome still fails `quality / correctness`.

### Dart and Flutter correctness §spec:flutter-correctness

Without a shared check, each Dart and Flutter project maintains its own
correctness steps, and most maintain an incomplete set: among the
adopters and the projects around them, fewer than half run the
analyzer, under a third check formatting, and half run their tests. Each
takes its SDK version from `.fvmrc`, from a literal in its workflow, or
from the `stable` channel alone.

The Dart and Flutter check is a script this repository publishes, with a
reusable workflow and a composite action that run it. For each package
it checks, the check shall:

- use the Flutter toolchain when the package depends on the Flutter SDK,
  and the Dart toolchain otherwise;
- resolve dependencies, run the analyzer with infos fatal, check
  formatting, and run the tests, each to completion, then fail when any
  of them failed, naming each;
- take the SDK version from the package's `.fvmrc` when one exists, and
  otherwise from the caller's `sdk-version` input, failing when neither
  names a version;
- when the caller asks for a floor leg, also run on the oldest SDK the
  package's `environment` constraint admits, where the analyzer fails on
  errors and warnings but not infos, formatting is not checked, and the
  tests run as on the pinned SDK;
- when the caller asks for a downgrade leg, also run on the pinned SDK
  with the package's direct dependencies resolved to the oldest versions
  their constraints admit, under the floor leg's analyzer and formatting
  rules;
- check each package directory the caller lists, or the repository root
  when it lists none.

A package's `.fvmrc` is the nearest one from its directory up to the
repository root, as fvm finds it, so a monorepo's single pin covers each of
its packages. `.fvmrc` names a Flutter release, so a Dart package with one
runs the Dart that release bundles. The `sdk-version` input names a Flutter
release for a Flutter package and a Dart release otherwise. A pin shall name
an exact release; a channel or a partial version such as `3.4` fails the
check. A Flutter package's floor is the lower bound of `environment.flutter`,
which the package shall declare to run the floor leg; a Dart package's floor
is the lower bound of `environment.sdk`. When dependency resolution fails,
the analyzer and the tests do not run, because neither can without resolved
dependencies, and the check fails naming resolution.

The downgrade leg lowers the packages under `dependencies` and leaves every
other package, `dev_dependencies` and their dependencies included, at the
version the pinned leg resolves. A local run of the downgrade leg restores
the package's `pubspec.lock` afterwards, so it leaves a developer's
resolution as it found it.

**Why a Flutter package's floor comes from `environment.flutter`:** a
Flutter release fixes the Dart it bundles, so the oldest Flutter release a
package admits is a Flutter fact. Deriving it from `environment.sdk` would
need Flutter's release index on every run, and the result would still be
the oldest Flutter release that bundles an admitted Dart, a release the
package's author may never have built against.

A project with private git dependencies names a GitHub App, as the
Python workflow's callers do, and the check fetches them with a
read-only token minted from it. The composite action mints the token and
routes git's github.com fetches through it, and the reusable workflow
passes its caller's App to the action, so both entry points take the App.

**Why the action mints the token:** the token has to be minted in the job
that fetches the dependencies, for the reason the Python workflow takes
the App's key itself. A project that runs the action in its own job has no
reusable workflow to mint for it, so minting in the workflow alone would
leave that project without private dependencies. The action is the one
step both entry points run, so it mints once for both.

Setup a project needs beyond the Dart and Flutter SDKs stays with the
project: system packages, native toolchains, caches, code generation and
platform builds. A project with such setup runs the composite action as
a step of its own job, after its own setup steps. A project without any
calls the reusable workflow. Either way, the job is one of the jobs its
`quality / correctness` summary depends on.

**Why a script, with a workflow and an action around it:** a project
whose `tools/ci.sh` runs the same checks locally and in CI, so a
passing local run predicts a passing CI run, keeps that property only
if the shared checks are something its script can call. Shipping the
checks as a script lets a developer, a project's own CI script and the
workflow run one implementation, the way symphonize's governance lint
backs its workflow, `/notation:lint` and the pre-commit hook.

**Why the project owns the SDK pin:** the Python workflow pins its lint
tools centrally because they are tools around the code. The Dart SDK is
the code's toolchain: its analyzer, its formatter and the language
version the code compiles against, which a developer's editor and local
runs read from `.fvmrc` too. A central pin would push every SDK upgrade,
and the code changes it brings, onto every adopter at once. `.fvmrc`
wins over the input because it is the pin the developer already runs;
the input serves packages without one.

**Why never the `stable` channel alone:** an unpinned channel moves the
analyzer and formatter under every project the day a release lands, so
a pull request fails for findings its author did not introduce, and the
same commit passes or fails depending on the day it runs.

**Why infos are fatal and formatting is checked:** an info left in place
becomes a warning in a later SDK, and an unformatted file turns every
later edit to it into a formatting diff. Both are cheap to keep at zero
and expensive to recover, so the pinned SDK enforces both on every
package.

**Why the floor leg relaxes infos and formatting:** a library's
`environment` constraint is a claim about every SDK it admits, which
only a build on the oldest one tests. That leg exists to prove the code
analyzes and passes its tests there. Lint rules and formatter output
change between SDK releases, so on the floor leg they report differences
in the tools, not defects in the code.

**Why a downgrade leg:** a library's dependency constraints are the same
kind of claim as its `environment` constraint. The project that uses the
library resolves against the whole admitted range, while the pinned leg
tests only its newest end, so a lower bound left behind when the code
starts using a newer API passes every pinned run. The downgrade leg
builds against the lower bounds, where that mistake fails the analyzer.
It relaxes infos and formatting for the floor leg's reason: the pinned
leg already enforces both, and the leg exists to prove compatibility.

**Rejected — downgrading every package:** a full downgrade also lowers
the test runner and its dependencies to combinations no one released
together, and the oldest of them fail to load on a current SDK. That
failure says nothing about the package, and a package's projects never
resolve its dev dependencies at all. Lowering only the direct
dependencies tests the bounds a project resolves against.

**Rejected — a system-packages input:** every system package list in the
surveyed projects belonged to one project's own needs: a USB library for
two device packages, a native toolchain and graphics libraries for one
application's renderer. An input for them would collect each project's
knowledge in the template, and an input cannot express a cache or a
build step. The composite action leaves that setup in the project, where
it already lives.

**Rejected — platform builds in the shared check:** building for a
platform needs that platform's runner and SDKs, and only applications
need it. A library's correctness does not, and an application owns its
build matrix.

**Tradeoff accepted:** the check has two entry points to keep in step,
the reusable workflow and the composite action. The workflow runs the
action, so they cannot diverge in what they check.

## Supply chain §spec:supply-chain
*Status: in progress*

An adopter pulls third-party code from its stack's package index and
from the GitHub Actions marketplace. Both are mutable, and both have been
compromised in the wild: in March 2025 `tj-actions/changed-files` moved
its existing tags to a commit that printed secrets into build logs, in
some 23,000 repositories. An advisory published after a dependency is
adopted stays invisible until something breaks, and each repository
wiring its own scanning by hand is the drift §spec:problem describes.

This repository publishes the checks, and the system shall:

- fail `quality / security` when a pull request introduces a dependency —
  a package or an Action — with a known advisory of HIGH or CRITICAL
  severity, naming the advisory, the affected package and the fixed
  version;
- fail `quality / security` when a workflow references an external Action
  by anything other than a 40-character commit SHA followed by a comment
  naming a release tag at that commit, the most specific one where several
  point at it (`# v7.0.1`, not `# v7`). Local references (`uses: ./...`)
  are exempt;
- accept a suppression only from a file the adopter tracks, each entry
  carrying an expiry date and a one-line justification. An expired
  suppression fails the check again;
- accept, for an external Action that publishes no release, a 40-character
  commit SHA followed by a `# <branch> <YYYY-MM-DD>` comment naming the
  branch and date of the pinned commit, when the adopter's
  `.github/unreleased-actions.yml` lists that Action by `owner/repo` with
  an expiry date and a one-line justification. An expired entry fails the
  check again, and a tag or branch reference never passes;
- report, without failing, advisories newly published against an
  adopter's default branch, weekly, to its GitHub Security tab;
- fail `quality / security` when the adopter's Dependabot configuration
  is missing or falls short of the one below, naming each gap.

An adopter shall also carry a Dependabot configuration for the
`github-actions` ecosystem and its stack's package ecosystem, at least
weekly, grouping minor and patch updates, with a 7-day cooldown. Its
updates commit as `chore(deps)`, a type Flywheel auto-merges, so each
version and security update lands once the required checks pass.

`quality / security` is an optional class (§spec:quality-classes). An
adopter emits it from a summary job (§spec:summary-jobs) that depends on
the security workflow's jobs, and the ruleset template does not require it
until every adopter emits it with real signal. The weekly audit runs
outside the quality phase: it has no pull request to gate, only findings
to report (§spec:pipeline-phases).

**Why scanning as well as Dependabot:** Dependabot bumps an adopter's SHA
pins and packages (§spec:stack-implementations) and raises security
updates, but it gates nothing. A pull request can land a vulnerable
dependency, or an Action with poor hygiene and no advisory yet, before
Dependabot has anything to say. Scanning gates introduction; Dependabot
handles response.

**Why check the Dependabot configuration:** Dependabot reports nothing
for a repository without a configuration, or for an ecosystem the
configuration leaves out. The gap stays invisible until someone reads
the file, so the check reads it on every pull request.

**Why dependency updates auto-merge:** across many adopters, a person
reading each bump does not review a dependency's source; they wait out
a soak period and merge. The cooldown is that soak, applied before the
pull request opens, and `quality / correctness` is the gate that holds
an update whose API change breaks the build or the tests. Security
updates skip the cooldown and land as soon as checks pass. `build` stays
outside Flywheel's auto-merge types, so a hand-written toolchain change
typed `build` still waits for review. **Tradeoff accepted:** an adopter
whose `quality / correctness` is thin lands updates on thin evidence, so
strengthening that class is what keeps auto-merge safe.

**Why osv-scanner:** one tool reads OSV.dev, which federates GitHub
Security Advisories, PyPA and pub advisories, and it reads both stacks'
lockfiles, `uv.lock` and `pubspec.lock`. One tool means one severity scale
and one suppression file, `osv-scanner.toml`, whose ignore entries take an
expiry. `actions/dependency-review-action` runs beside it on pull
requests to show the dependency delta in the review UI; it adds a view of
what changed and does not replace the gate over the whole closure.
**Tradeoff accepted:** osv-scanner reads workflow `uses:` references only
through its experimental GitHub Actions extractor, so Action advisories
rest on a plugin that may change. The pin-shape check does not depend on
it.

**Why block at HIGH:** package and Action ecosystems accumulate LOW and
MEDIUM advisories continuously. Gating on them fails pull requests for
reasons their authors did not touch and teaches reviewers to ignore the
gate. CVSS HIGH and CRITICAL cover remote code execution, privilege
escalation and credential exposure, which are worth blocking a merge for.
The threshold is the workflow's, one value for every adopter, and the
weekly audit reads the same value.

**Why SHA pins as well as scanning:** an Action's tag is mutable. A
maintainer, or a stolen account, can force-push `v4.2.2`, and every
workflow pinned to it runs different code on its next run; package indexes
refuse a republished version, and the Actions marketplace does not. A SHA
pin makes the workflow file its own lockfile. Scanning catches a known
advisory; a pin catches the structural defect before any advisory exists,
and fails on the pull request that introduced it. GitHub's
immutable releases freeze point-release tags where a maintainer opts in,
but floating major tags stay mutable, so pins remain the durable defence.
The version comment is required because a 40-character hash tells a
reviewer nothing about whether a bump is plausible.

**Why the comment is checked against the tags:** a comment's format
cannot show whether it is true. An update that moves a pin and leaves a
major-only comment behind produces `# v5` on a `v7.0.1` commit, which
reads as two majors stale. Reading the tags at the pinned commit catches
that, accepts a project whose releases are major-only, and names the
exact tag to use. The check reads tags over the network; where a
repository's tags cannot be read, it falls back to the comment's shape
and warns rather than passing silently.

**Why suppressions expire:** a suppression justified by "the vulnerable
path is unreachable here" stops being true after a refactor, and a
permanent entry never says so. An expiry forces a recheck on a date the
reviewer chose.

**Why an exception for unreleased Actions:** some maintained Actions
publish no release at all, because the projects behind them consume them
from the default branch. A SHA pins such an Action's code as firmly as any
other, so the version comment is the one requirement it cannot meet, and
the exception relaxes only that. The branch and date in its place still
tell a reviewer whether a bump is plausible. No version update can be
proposed for a reference with no version, so the entry's expiry is what
prompts a recheck of whether upstream has started releasing.

**Rejected — vendoring an unreleased Action:** copying it into each
adopter that uses it moves upstream's maintenance into every one of them,
and its updates then arrive by hand-copying instead of through a reviewed
bump.

**Why a weekly audit as well as the gate:** most advisories affecting a
repository are published after the dependency merged, which a
pull-request gate never sees.

**Why a Scorecard self-audit, and as a template:** `ossf/scorecard-action`
asks whether the adopting repository is itself hardened — token
permissions, pinned dependencies, branch protection — which is a
different question from whether its dependencies are vulnerable. It
reports to the Security tab and gates nothing. Publishing its results
constrains the calling workflow itself: no workflow-level environment or
write permissions, and only an approved list of steps. A reusable call is
not documented as supported, so this repository publishes the workflow as
a file an adopter copies.

**Constraints:**

- The pull-request scan runs in parallel with an adopter's other quality
  jobs and completes within 30 seconds.
- Every scanner and feed is free: OSV.dev, GitHub Security Advisories,
  OpenSSF Scorecard and Dependabot. **Rejected —** Snyk, Socket.dev and
  Mend.io, on cost.
- A failure names an advisory ID (`GHSA-…` or `CVE-…`), the affected
  package and the fixed version. A failure that says only that something
  is vulnerable is rejected.

**Scope boundaries:**

- System packages a workflow installs with `apt-get` or `brew` belong to
  the runner image's maintainer.
- Code no package index serves — a vendored SDK, a host-installed runtime
  library — has no advisory feed and stays the adopter's concern.
- Release integrity — immutable releases, published only once every
  artifact is attached — belongs to the release, build and publish phases
  (§spec:pipeline-phases), which Flywheel and each adopter own.

## Release automation §spec:release-automation
*Status: complete*

This repository releases with Flywheel and carries the full ruleset
template (§spec:ruleset-template), so it adopts everything it publishes.
A merge that warrants a release produces a semantic-release version and
a `v<version>` tag continuing the existing tag sequence. The repository
carries no major-version tag such as `v0` or `v1`.

**Why Flywheel:** the template requires `flywheel/conventional-commit`
and lists the Flywheel App as a bypass actor. A repository on another
release tool can carry only part of the template, which would leave the
contract unexercised in the one repository that defines it.

**Why no floating major tag:** Flywheel moves no floating tag, and the
template's tag namespace ruleset forbids the force push that moving one
takes. Adopters pin commit SHAs, which Dependabot bumps, so a floating
tag serves no adopter.

**Why no stale major tag either:** Dependabot orders a bare major tag
above every `v0.x` release. A major tag left on an old commit is
therefore proposed to every adopter as an upgrade, and the workflow it
names may not exist at that commit.

**Tradeoff accepted:** a caller pinned to a major tag rather than a
commit SHA does not resolve. Its workflow fails to load and runs no
jobs, so the caller surfaces on its next run.

**Scope boundary:** symphonize stays on release-please. It tags each
plugin separately, and Flywheel scopes tag prefixes to release streams,
not packages.

**Rejected — release-please with a partial template:** the
conventional-commit check and the App bypass would go untested in the
repository that publishes them.

## Ruleset template §spec:ruleset-template
*Status: in progress*

Every adopter carries the same four rulesets:

| Ruleset | Targets | Rules | Bypass |
|---|---|---|---|
| Loss prevention | default branch | no deletion, no force push | none |
| Review | default branch | pull request with zero approvals; required checks `flywheel/conventional-commit` from the Flywheel App, and `quality / governance` and `quality / correctness` from GitHub Actions; not strict | Flywheel App |
| Tag namespace | `v*`, `*/v*` tags | no deletion, no force push | Flywheel App |
| Required signatures | default branch | signed commits | Flywheel App |

Ruleset names are exact, because application matches rulesets by name
(§spec:ruleset-application). Each ruleset sets every parameter GitHub
exposes, including preview options such as the extra approval for
unattributed Copilot pull requests.

The owner's Flywheel App ID is the template's only variable: it names
the bypass actor and the source of `flywheel/conventional-commit`. A
multi-stream repository also targets its Flywheel-managed branches,
read from its `.flywheel.yml`, beside the default branch. Each adopter
stores the App's private key in both its Actions and its Dependabot
secret stores.

**Why the App ID varies:** Flywheel requires each adopter to create a
private App of its own (Flywheel ADR 0002), so each owner's App has a
different ID.

**Why not strict:** a strict ruleset requires each pull request to be
up to date before it merges, so every merge leaves every other open
pull request behind, to be updated and tested again. Dependabot updates
a pull request only on a conflict, and native auto-merge does not
update one at all, so a queued update waits behind until a person
updates it. A merge queue keeps strict's guarantee without that cost:
it tests each pull request merged onto the latest default branch. Where
the plan offers a queue, an adopter enables it; elsewhere the
default-branch run (§spec:summary-jobs) catches a broken combination
after it lands. **Tradeoff accepted:** Flywheel releases on the push
that merges, before that run finishes, so a combination that breaks
only once merged can be tagged and released before the run reports.
The release is fixed forward. Flywheel's `release_as_draft` delays only
the GitHub Release, not the tag, so it does not close this gap.

**Why pinned sources:** a required check from any source also accepts a
commit status. Anyone with status write access can post a successful
status under a required name, and the ruleset passes without the check
running and without a trace in the pull request's diff. Pinning each
check to the integration that produces it closes that route. It narrows
the gap rather than closing it: a workflow on another branch can still
post a check run under a required name with its token, which takes
write access and leaves a workflow file behind.

**Why GitHub Actions for the quality checks:** summary jobs run in
Actions, and the Actions integration has one ID for every owner, so the
pin adds no variable.

**Why the Dependabot secret:** a Dependabot-triggered run reads the
Dependabot secret store, not the Actions store. Without the App key
there, Flywheel posts `flywheel/conventional-commit` with the workflow
token, the App-pinned check rejects it, and the pull request stays
blocked. **Tradeoff accepted:** a repository missing that secret blocks
its Dependabot pull requests. That failure is visible; a forged status
is not.

**Why every parameter explicitly:** GitHub adds ruleset parameters on
its side, with defaults of its choosing. A template that omits one
inherits whatever default applied when each repository's ruleset was
created, which is drift the template cannot see.

**Why the default branch by alias:** `~DEFAULT_BRANCH` holds for a
repository whose default branch is not `main`, so the template needs no
per-repository branch name.

**Rejected — GitHub's ruleset export and import:** an export embeds the
App's actor ID, so a file exported under one owner does not import
correctly under another.

### Organization and repository level §spec:ruleset-levels

The four rulesets live at one of two levels, rendered from the same
template:

- **Organization level**, where the organization's plan allows
  organization rulesets. The organization carries each ruleset once, and
  each targets the repositories whose `bug-free-happiness` custom
  property is `v1`. Organization owners define the property as a single
  select; organization owners and repository admins set it on a
  repository.
- **Repository level**, for a user account and for an organization
  without that plan. Each adopting repository carries its own copy.

The two variants differ only in where they are created and in one added
condition: the organization variant matches the `bug-free-happiness`
property beside its branch or tag targets. Rules, pinned check sources
and the App bypass are identical.

A repository shall carry no ruleset or classic branch protection that
duplicates or predates the template. GitHub enforces every ruleset and
classic protection that applies to a branch, and a bypass exempts an
actor only from the ruleset that lists it. A leftover copy without the
App bypass, or a classic protection rule, rejects Flywheel's release
push even though the template's ruleset allows it. This repository hit
exactly that: a classic protection rule requiring a retired check
rejected the App's first release push.

**Why a custom property:** it makes adoption a per-repository switch
that anyone can read, in an organization where most repositories do not
yet emit the summary jobs. Targeting every repository would block each
one on checks it never reports. A name pattern would couple adoption to
naming, and a hand-picked repository list would change the ruleset for
every adopter added.

**Why the property names this repository, and its value a major
version:** a repository's settings then name the source of its rules. A
breaking change to the template, such as a newly required check class,
ships as a new major version of this repository and a new property
value, so repositories move between versions one at a time. A single
select, not a true/false property, is what lets two versions coexist.

**Why organization level where available:** one copy per organization
cannot drift between its repositories, and only organization owners can
change it. Repository admins can still add stricter repository rules,
but cannot weaken the shared ones.

**Tradeoff accepted:** below GitHub Enterprise, a ruleset has no
evaluate mode that reports what it would block without enforcing it.
Setting the property on one repository, then confirming a pull request
and a release there, stands in for that dry run.

## Ruleset application §spec:ruleset-application
*Status: not started*

Applying the template is idempotent at either level
(§spec:ruleset-levels). It creates missing rulesets, updates existing
ones in place by name, and removes rulesets the template supersedes. At
organization level, application also covers the `bug-free-happiness`
property's definition; adopting a repository then means setting that
property on it and removing its repository-level rulesets.

An audit mode reports, without changing anything:

- live rulesets that differ from the template, at either level;
- repository-level rulesets on a repository the organization rulesets
  already cover;
- classic branch protection on an adopting repository's default branch.

At repository level, Flywheel's `apply-rulesets.sh` applies the
template. This repository publishes the template as data and does not
fork the tool. Flywheel's script needs five changes first, raised
upstream:

- `--required-checks` extends the default `flywheel/conventional-commit`
  rather than replacing it, as the script's own usage text describes.
- Required checks with their sources, and targets, come from a file,
  so every adopter reads one list.
- Targets include `~DEFAULT_BRANCH`.
- A required-signatures ruleset is part of the applied set.
- An audit mode compares live rulesets against the file, and reports
  leftover repository rulesets and classic branch protection.

**Why audit separately from apply:** drift is the failure this
repository exists to prevent. A report listing every divergent
repository shows the scale of a change before anything is applied.

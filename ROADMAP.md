# bug-free-happiness — Roadmap

## Organization rulesets §road:org-rulesets

### Render either ruleset level §road:render-ruleset-levels

Add `rulesets/render.sh`, which writes the repository or organization
variant of each ruleset in `rulesets/` to a given directory with the App
ID substituted, the organization variant adding the `bug-free-happiness`
= `v1` repository-property condition, and document it in
`rulesets/README.md`. §spec:ruleset-levels §spec:ruleset-application.

### Create the organization rulesets §road:create-org-rulesets

In one organization on a plan with organization rulesets, define the
single-select `bug-free-happiness` custom property with the value `v1`,
and create the four rulesets from the organization variant, targeting
no repository yet. §spec:ruleset-levels §spec:ruleset-application.
Depends on §road:render-ruleset-levels. Maintainer action: an agent's
token cannot change organization settings.

### Adopt one repository at organization level §road:adopt-org-repository

Set `bug-free-happiness` to `v1` on one Flywheel-managed repository that
already emits the summary jobs, then delete its repository-level
rulesets and confirm it has no classic branch protection.
§spec:ruleset-levels §spec:ruleset-template §spec:problem. Depends on
§road:create-org-rulesets. Maintainer action: an agent's token cannot
change repository settings.

**Verify:** Confirm the repository lists no repository-level rulesets,
its branch rules come only from the four organization rulesets, and
classic branch protection is disabled. Compare each live organization
ruleset against the rendered organization variant, and confirm they
match in name, conditions, parameters, check sources and bypass actors.
Open a PR whose `quality / correctness` dependency fails, and confirm the
merge is blocked. Merge a `fix:` PR, and confirm Flywheel's release push
succeeds and tags the next version. Confirm a repository without the
property shows none of the organization rules on its default branch.

## Python correctness workflow §road:python-correctness

### Publish the Python correctness workflow §road:python-correctness-workflow

Add reusable `.github/workflows/python-correctness.yml` that runs a uv
project's linter, format check, type checker and tests.
§spec:stack-implementations.

### Self-test against Python fixtures §road:python-fixtures

Add a passing uv project and one failing project per check (lint,
format, types, tests) under `tests/fixtures/python/`, and make
`quality / correctness` in `.github/workflows/quality.yml` depend on a
call per fixture, each naming its expected failure through `expect`,
plus a mypy call on the passing project. §spec:stack-implementations
§spec:summary-jobs §spec:quality-classes. Depends on
§road:python-correctness-workflow.

**Verify:** On a PR, confirm every Python call passes, each failing
fixture's log shows its named check failing and the others passing, and
`quality / correctness` is green. Break the passing fixture's test, and
confirm `quality / correctness` fails and blocks merge.

## Type checking everywhere §road:type-checking

### Type-check the last untyped adopter §road:type-check-last-adopter

Bring the one Python adopter that calls the workflow without a type
checker to pyright or mypy: add type stubs for its untyped C-extension
dependency, fix the remaining findings, and drop `type-checker: none`.
§spec:stack-implementations. Maintainer action in that repository.

### Migrate the mypy adopters to pyright §road:migrate-mypy-adopters

Move each adopter that calls the workflow with `type-checker: mypy` to
pyright, fixing the findings pyright adds, then remove `mypy` from the
input. §spec:stack-implementations. Maintainer action in each adopter.

### Remove the transitional none §road:remove-type-checker-none

Remove `none` from `python-correctness.yml`'s `type-checker` input, so a
caller naming it fails. §spec:stack-implementations. Depends on
§road:type-check-last-adopter.

**Verify:** Confirm no adopter's call names `type-checker: none`. Call
the workflow with `none` from a fixture, and confirm the job fails with
an error naming the accepted values.

## Dependabot configuration check §road:dependabot-config-check

### Publish the Dependabot configuration check §road:dependabot-config-job

Add reusable `.github/workflows/security.yml` with a job that fails when
the caller's Dependabot configuration is missing, lacks an entry for
`github-actions` or for the ecosystem of a Python or Dart manifest the
caller tracks, schedules an entry less often than weekly, or groups
none of an entry's minor and patch updates. Self-test it from a
`quality / security` summary job in `.github/workflows/quality.yml`
against fixtures under `tests/fixtures/dependabot/`.
§spec:supply-chain §spec:summary-jobs §spec:quality-classes.

**Verify:** On a PR, confirm the fixtures job reports every fixture as
`ok`, each failing fixture's output naming its gap, and the call on the
pass fixture and `quality / security` both pass with no failed job in the
run. Change the pass fixture's interval to `monthly`, and confirm
`quality / security` fails.

## Security class §road:security-class

### Add the advisory gate §road:advisory-gate

Add a job to `security.yml` that runs `google/osv-scanner-action` over the
caller's lockfiles, and its workflow references through the GitHub
Actions extractor. It fails on HIGH or CRITICAL advisories, annotates
MEDIUM and LOW ones, reads suppressions from the caller's
`osv-scanner.toml`, and refuses a suppression without an expiry.
§spec:supply-chain.

### Show the dependency delta on pull requests §road:dependency-review

Add `actions/dependency-review-action` to `security.yml` on pull
requests, at the gate's threshold. §spec:supply-chain. Depends on
§road:advisory-gate.

### Self-test against security fixtures §road:security-fixtures

Add a passing fixture and a failing one under `tests/fixtures/security/`:
a lockfile pinning a package with a known HIGH advisory. The pin-shape
check already has its fixtures under `tests/fixtures/pin-shape/`. Make
the `quality / security` summary job in `.github/workflows/quality.yml`
also depend on a call expecting each outcome. §spec:supply-chain
§spec:summary-jobs §spec:quality-classes. Depends on §road:advisory-gate.

**Verify:** On a PR, confirm the checks list shows the security workflow
passing on the passing fixture and failing on the failing one, the
advisory job naming an advisory ID, the package and the fixed version, with
`quality / security` green because each outcome matched. Add an expired
suppression to the passing fixture's `osv-scanner.toml`, and confirm
`quality / security` fails. Confirm a grouped Dependabot PR bumping a
SHA pin passes the pin-shape check, and that the Flywheel App's
`flywheel/conventional-commit` check passes on it.

## Supply-chain reports §road:supply-chain-reports

### Publish the weekly advisory audit §road:advisory-audit

Add reusable `.github/workflows/security-audit.yml` that runs
osv-scanner over the caller's default branch at the gate's threshold and
uploads SARIF to the Security tab, failing nothing, and call it weekly
from this repository. §spec:supply-chain §spec:pipeline-phases. Depends
on §road:advisory-gate.

### Publish the Scorecard template §road:scorecard-template

Add `templates/scorecard.yml`, a workflow running `ossf/scorecard-action`
with published results within the action's workflow restrictions and
uploading SARIF to the Security tab, and copy it into this repository's
`.github/workflows/`. §spec:supply-chain.

**Verify:** Confirm this repository's weekly audit run completes, and its
findings, if any, appear among the Security tab's code scanning alerts
without failing a check. Confirm the Scorecard run completes, its
findings appear there, and the public Scorecard page for this repository
shows the latest scan date.

## Ruleset template §road:ruleset-template

### Draft Flywheel's ruleset-application requests §road:flywheel-apply-requests

Write the five `apply-rulesets.sh` change requests to
`docs/upstream/flywheel.md` for the maintainer to file.
§spec:ruleset-application. Maintainer action: an agent's token cannot
open issues.

### Apply the template to a pilot adopter §road:pilot-ruleset-apply

Audit, then apply, `rulesets/` to one Flywheel-managed Python adopter
whose summary jobs depend on the Python correctness workflow.
§spec:ruleset-application §spec:ruleset-template §spec:pipeline-phases
§spec:problem. Depends on
§road:python-fixtures. Blocked — Flywheel's `apply-rulesets.sh` lacks the
changes in §road:flywheel-apply-requests. Unblocked when Flywheel
releases them.

**Verify:** Run the audit against the pilot before applying, and confirm
it lists every difference from `rulesets/`. Apply, rerun the audit, and
confirm it reports no drift. Confirm a Dependabot PR in the pilot
satisfies `flywheel/conventional-commit`. Open a PR whose test fails,
and confirm it cannot auto-merge.

## Run cost in the published workflows §road:run-cost

### Prepare the published workflows §road:prepare-published-workflows

Lint and type-check `bfh-check` in `.github/workflows/quality.yml`, and
share one fixture harness between the Dependabot and pin-shape fixture
jobs there, closing two of the gaps recorded in §spec:architecture.

### Add timeouts and a runner input to the stack workflows §road:stack-workflow-inputs

Give every job in `python-correctness.yml`, `flutter-correctness.yml`
and `security.yml` a timeout, and give each workflow a timeout input and
a runner input. §spec:run-cost. Depends on
§road:prepare-published-workflows.

### Merge the security checks into one job §road:merge-security-jobs

Run the Dependabot configuration check and the pin-shape check as steps
of one job in `security.yml`, each step running after a failure.
§spec:run-cost §spec:supply-chain. Depends on
§road:stack-workflow-inputs.

### Lint the caller's workflows in the stack job §road:stack-workflow-lint

Run actionlint over the caller's workflows as steps of the job in
`python-correctness.yml` and once per run in `flutter-correctness.yml`,
with an input that turns it off for the self-test's fixture calls, and a
failing fixture under `tests/fixtures/`. §spec:quality-pipeline
§spec:run-cost. Depends on §road:stack-workflow-inputs.

### Apply the run-cost rules to this repository §road:self-run-cost

Give `.github/workflows/quality.yml` the concurrency group and job
timeouts §spec:run-cost names, drop its own actionlint job in favour of
the stack job's, and show the concurrency group and the new inputs in
the README's usage example. §spec:run-cost §spec:summary-jobs. Depends
on §road:merge-security-jobs and §road:stack-workflow-lint.

**Verify:** On a PR, confirm every job in the run has a timeout, the
checks list shows one security job where there were two, and
`quality / correctness` is green. Break a workflow in a fixture, and
confirm the stack job fails naming actionlint while its other checks
still report. Push a second commit to the PR while the first run is in
progress, and confirm the first run is cancelled. Merge two PRs in quick
succession, and confirm both default-branch runs complete.

## Quality pipeline §road:quality-pipeline

### Publish the quality pipeline §road:publish-pipeline

Add reusable `.github/workflows/quality-pipeline.yml`, which runs
Flywheel's classifier, the governance lint, the named stack's workflow
and, when asked, the security workflow, and emits the `governance`,
`correctness` and `security` summary jobs. §spec:quality-pipeline
§spec:summary-jobs §spec:run-cost. Depends on §road:self-run-cost.

### Self-test the pipeline §road:pipeline-self-test

Call the pipeline from `.github/workflows/quality.yml` for the Python,
Flutter and `none` stacks against the passing fixtures, from caller jobs
not named `quality`, so the self-test posts no second
`quality / <class>` check, and make `quality / correctness` depend on
each call. §spec:quality-pipeline §spec:summary-jobs. Depends on
§road:publish-pipeline.

### Document the caller and the two tiers §road:document-pipeline

Show the standard adopter's caller workflow in `README.md`, list the
pipeline's inputs, and describe when an adopter keeps local summary
jobs. §spec:quality-pipeline. Depends on §road:pipeline-self-test.

### Move a standard adopter to the pipeline §road:adopt-pipeline

Replace the quality workflow of one Python adopter whose jobs all
finish in seconds with a caller of the pipeline. §spec:quality-pipeline
§spec:problem. Depends on §road:document-pipeline. Maintainer action in
that repository.

**Verify:** In the adopter, open a PR, and confirm the checks list shows
`quality / governance` and `quality / correctness` from the pipeline,
the branch ruleset is satisfied without change, and the PR merges.
Break a test in the adopter, and confirm `quality / correctness` fails
and blocks the merge. Confirm the adopter's quality workflow holds only
triggers, a concurrency group and the `quality` job.

# State-Based Workflow

*Deep dive on `state-based-workflow.yml` — the push-triggered, approval-gated release chain that builds a fresh package for each environment. See `README.md` for prerequisites and one-time ADO setup shared with [`ad-hoc-workflow.yml`](./ad-hoc-workflow.md).*

## 1. What "state-based" means here

This workflow builds via DBmaestro's *state-based* `CustomBuild` mode: each package is produced by diffing the triggering commit against the **current live state** of the specific environment it's headed to — not by reusing one package across every environment. Because Release Source, UAT_Env_1, Pre_Prod_Env_1, and Prod_Env_1 can each be at a different live state, this means **N independent build-then-upgrade cycles, one per environment**, each producing its own package named `<7-char short commit hash>-<TargetEnvName>` (e.g. `50f5aac-Release-Source`) — every package from one run shares the same commit hash, but they are not the same package.

**Trigger: every push to `main` in `example-ado-source-control`**, except a push that only touches a root-level pipeline YAML file (`/*.yml` is excluded from the trigger's `paths:`, so changes to the pipeline definitions themselves don't kick off a release run).

## 2. Architecture: a thin trigger file, and a shared template

Azure DevOps only self-triggers off YAML committed in the triggering repo, so a thin wrapper has to live in `example-ado-source-control`, while the actual multi-stage chain lives once in this `example-ado-pipelines` repo:

- **`example-ado-source-control/state-based-workflow.yml`** — the thin wrapper. [View it](./example-ado-source-control/state-based-workflow.yml).
- **`example-ado-pipelines/azure-devops/templates/state-based-workflow.template.yml`** — the real pipeline. [View it](./azure-devops/templates/state-based-workflow.template.yml).

```yaml
# example-ado-source-control/state-based-workflow.yml (abridged)
trigger:
  branches:
    include:
      - main
  paths:
    exclude:
      - /*.yml   # root-level pipeline definitions - changes to the pipeline
                 # code itself shouldn't trigger a release run

resources:
  repositories:
    - repository: adoPipelines
      type: github
      name: DBMaestroDev/example-ado-pipelines
      endpoint: 'DBMaestroDev'
      ref: refs/heads/main

extends:
  template: azure-devops/templates/state-based-workflow.template.yml@adoPipelines
  parameters:
    dBmaestroProjectName: 'Example-ADO'
    runnerPool: 'dbmaestro-windows'
```

**Setup note:** `DBMaestroDev` above is just this guide's own example deployment — in your setup, both `example-ado-pipelines` and `example-ado-source-control` live in **your own** GitHub org. The `adoPipelines` resource can reuse the same GitHub service connection already required for `example-ado-source-control`, provided that connection is scoped to `example-ado-pipelines` too.

Every additional DBmaestro project's own source-control repo needs an equally thin copy of this wrapper (same shape, its own `dBmaestroProjectName`/`runnerPool` values) — not a copy of the whole template.

### Template parameters (2.2.1)

| Parameter | Default | Meaning |
|---|---|---|
| `dBmaestroProjectName` | (required) | DBmaestro project for every CustomBuild and upgrade. |
| `runnerPool` | `DBMaestro` | Agent pool for every job. |
| `agentJarPath` | DOP Server agent path | `DBmaestroAgent.jar` on the agent. |
| `sourceEnvName` | `Dev_Env_1` | `-SourceEnvName` of every CustomBuild. With `-SourceVersionType "Specific Commit"` this only selects the Git repository the commit is read from, so it can be any environment whose schema is connected to the repository (it doesn't have to be a Dev environment). |
| `sourceBranchName` | empty | `-SourceBranchName` of every CustomBuild; not passed when empty. Set it to the branch the pipeline triggers on when the source environment isn't tied to that branch (Sandbox projects, several streams). |
| `targets` | Release Source, UAT_Env_1, Pre_Prod_Env_1, Prod_Env_1 | Target environments in promotion order. Each entry: `env` (DBmaestro env name), `stage` (stage id prefix, letters/digits/_), `preApprovalEnvironment` (ADO Environment), optional `reviewPackageEnvironment` (extra gate between build and upgrade), optional `sourceEnv` (build from that earlier target's live schema instead of the commit, section 6), optional `mergeForwardCheck: true` (section 6). |

The defaults reproduce the 1.x chain exactly, so a wrapper that passes only `dBmaestroProjectName`/`runnerPool` (like the one above) needs no change. 1.x's per-environment gate parameters (`releaseSourcePreApprovalEnvironment`, ...) are gone: gate names are part of each `targets` entry now.

## 3. Stage-by-stage walkthrough

The chain is a single sequential run: `Init` resolves the commit hash once, then each entry of `targets` gets its own pre-approval → build → upgrade trio, chained one after another; a target with a `reviewPackageEnvironment` gets an extra review gate before its upgrade. With the default `targets`:

1. **Init — Resolve Commit Hash.** Checks out `self` with `fetchDepth: 0` and runs `git rev-parse --short=7 HEAD`, publishing the result as an output variable (`resolve.commitHash`) that every later Build stage reads via `stageDependencies.Init.Init.outputs[...]`.
2. **Release Source leg:**
   - **Release Source - Pre-Approval Gate** — Environment `Release-Source-pre-approval`.
   - **Release Source - Build Package** — runs `java -jar DBmaestroAgent.jar -CustomBuild -SourceProjectName "<dBmaestroProjectName>" -SourceEnvName "<sourceEnvName>" [-SourceBranchName "<sourceBranchName>"] -TargetProjectName "<dBmaestroProjectName>" -TargetEnvName "Release Source" -SourceVersionType "Specific Commit" -TargetVersionType "Live Version" -CreatePackage True -PackageName "<hash>-Release-Source" -AdditionalInformation "<hash>" ...` inline, publishing the package name as an output variable.
   - **Upgrade - Release Source** — runs `java -jar DBmaestroAgent.jar -RunPackageAsAdHoc -ProjectName "<dBmaestroProjectName>" -EnvName "Release Source" -PackageName "<hash>-Release-Source" -ScriptType "Upgrade" -RunPackage True ...` inline.
3. **UAT_Env_1 leg** — same three-stage shape: pre-approval gate (`UAT_Env_1-pre-approval`) → build (`-TargetEnvName "UAT_Env_1"`) → upgrade.
4. **Pre_Prod_Env_1 leg** — same shape again: pre-approval gate (`Pre_Prod_Env_1-pre-approval`) → build (`-TargetEnvName "Pre_Prod_Env_1"`) → upgrade.
5. **Prod_Env_1 leg — four stages, not three:**
   - **Prod_Env_1 - Pre-Approval Gate** — Environment `Prod_Env_1-pre-approval`.
   - **Prod_Env_1 - Build Package** — same `CustomBuild` shape as the other legs (`-TargetEnvName "Prod_Env_1"`).
   - **Prod_Env_1 - Review Package Gate** — Environment `Prod_Env_1-review-package`. A second, separate manual gate specific to Prod_Env_1: after the package is built, someone reviews it before the final upgrade is allowed to run.
   - **Upgrade - Prod_Env_1** — same `-RunPackageAsAdHoc`/`Upgrade` shape as the other legs, gated on both the review-package approval and the earlier build stage.

Stage ids are built from each target's `stage` value: `<stage>PreApproval`, `Build<stage>`, `<stage>ReviewPackageApproval`, `Upgrade<stage>`.

Unlike the ad-hoc workflow's four independent legs, this chain is **strictly sequential**. Each Pre-Approval stage has no `dependsOn`, so Azure DevOps runs it after the stage defined just before it (the previous target's Upgrade, or `Init` for the first target); Build, Review and Upgrade stages list their predecessor explicitly. `Init` is also listed as a dependency of every Build stage, purely so its `stageDependencies.Init...` output variable resolves; it doesn't change execution order. There is no `dependsOn: []` anywhere in this template — that pattern is specific to `ad-hoc-workflow.yml`'s four parallel legs (see `ad-hoc-workflow.md` section 3).

Every `Build*` job passes `-SourceEnvName "<sourceEnvName>"` (default `Dev_Env_1`) and, when set, `-SourceBranchName "<sourceBranchName>"`. With `-SourceVersionType "Specific Commit"` the source environment only tells DBmaestro which repository (and, without `-SourceBranchName`, which branch) holds the commit; the package is the difference between that commit and the **target's** live schema (`-TargetVersionType "Live Version"`).

A target with `sourceEnv` is built differently: `-SourceEnvName "<sourceEnv>" -SourceVersionType "Live Version"`, so its package is the difference between the previous environment's live schema and the target's. The Build stage first runs **Confirm <sourceEnv> unchanged since its upgrade**, and the source environment's Upgrade stage ends with **Record <env> state for promotion** (only generated when a later target promotes from it).

Because everything — build, gate, upgrade — runs inline as part of the one pipeline run, a failed build or upgrade step fails its own stage immediately (non-zero exit code), and every stage depending on it is skipped automatically. There's no separate queued pipeline whose pass/fail an approver needs to check by hand before approving the next gate (see `README.md` section 3a).

## 4. Test

1. Push a commit to `main` in `example-ado-source-control` (not touching only a root-level `.yml` file) and confirm a new `state-based-workflow.yml` run starts.
2. Confirm the `Init` stage resolves a 7-character commit hash matching the pushed commit.
3. Approve the **Release Source pre-approval** gate and confirm the Release Source build produces a package named `<hash>-Release-Source`, then confirm the upgrade step succeeds.
4. Confirm the run then waits on **UAT_Env_1 pre-approval** — not before, since this workflow is strictly sequential.
5. Repeat approvals through UAT_Env_1 and Pre_Prod_Env_1.
6. At Prod_Env_1, confirm the run pauses twice: first at **Prod_Env_1 pre-approval** (before the build), then again at **Prod_Env_1 review-package** (after the build, before the upgrade) — approving the first should not skip the second.
7. Confirm the final **Upgrade - Prod_Env_1** stage succeeds and the run completes.

## 5. Troubleshooting

For general setup issues (missing service connections, PowerShell/Java on the agent, environment permissions, notification subscriptions), see the Troubleshooting section in `README.md`.

| Symptom | Fix |
|---|---|
| Every Build stage fails immediately | Confirm the DBmaestro project has the environment named in `sourceEnvName` (default `Dev_Env_1`). |
| CustomBuild fails with "Schema is not connected to repository" | `sourceEnvName` names an environment whose schema has no Git repository. Use one that does (in a Sandbox project, the Release Source environment). |
| CustomBuild fails with "Build sources are in incompatible versions" | `Database.Metadata.json` in the repository records a `DatabaseVersion` that differs from the live database server's version. Update it to the server's version. |
| The package doesn't contain the stream's changes, or a build reports "no differences" for a commit that has changes | `sourceBranchName` is empty or wrong. CustomBuild then looks for the commit on the source environment's own branch (in a Sandbox project, `rs`'s default branch), doesn't find it, and reports no differences with exit code 0. Set it to the branch the pipeline triggers on. |
| `Merge forward first: <env> last received commit ...` | Section 6: another stream deployed to this shared environment after your branch diverged. Merge that branch into yours, retest in your QA, then run again. |
| Warning `No package created: <env> already matches commit ...`, then the upgrade prints "Nothing to deploy" | Expected: the target's live schema already equals the commit (for example a re-run, or a merge that brought no database changes of its own). CustomBuild creates no package in that case, so the upgrade has nothing to run. |
| `<sourceEnv> changed since this run upgraded it: it received '...'` | Live promotion (section 6): something was deployed to the source environment between this run's upgrade of it and the next target's build, so it no longer holds what this run tested. Run the pipeline again. |
| `<env> received '...' after this run built ...` | Another pipeline upgraded this shared environment between this run's build and its upgrade. Run the pipeline again; the new build compares against the new live state. |
| `stageDependencies.Init.Init.outputs['resolve.commitHash']` resolves empty, or a Build stage can't find the commit hash | Confirm the `Init` stage is listed in the failing Build stage's `dependsOn` (it must be, alongside the preceding pre-approval stage) — the `Init` job/step names (`Init`/`resolve`) must match exactly what the `stageDependencies` expression references. |
| A later leg's Upgrade step runs against an unexpectedly old/wrong package | Each `Upgrade*` stage reads its package name from its own leg's Build stage output (`stageDependencies.Build<Env>.Build<Env>.outputs['build.packageName']`) — confirm the Build stage it depends on actually ran (and succeeded) in the same run, not a prior one. |
| The Prod_Env_1 upgrade runs without a package review ever happening | Confirm the Prod_Env_1 entry of `targets` has a `reviewPackageEnvironment` — the Review Package stage is only generated for targets that set it. |
| Legs appear to run out of order, or a later environment's gate opens before an earlier one's upgrade finished | This workflow is intentionally strictly sequential (no `dependsOn: []` anywhere) — if you see a gate open early, check that stage's `dependsOn` in the template rather than assuming a parallel-legs design like `ad-hoc-workflow.yml`'s. |
| `java : The term 'java' is not recognized...` | Java isn't installed on the agent, or isn't on the PATH the agent service sees — every inline `CustomBuild`/`Upgrade` step needs `java` to run `DBmaestroAgent.jar`. See `README.md` section 2. |
| `extends` template not found, or a parameter is rejected as unexpected | The `adoPipelines` resource doesn't resolve, or a parameter name/spelling in the wrapper's `extends: parameters:` block doesn't match what `azure-devops/templates/state-based-workflow.template.yml` declares — compare the two side by side (section 2). |

## 6. Several streams, one DBmaestro project (Sandbox)

This is the setup for a project where several development environments share one DBmaestro project and one Git repository. Each Dev environment works on its own branch (`dev01`, `dev02`, `dev03`) and has its own pipeline and its own QA database; a push to that branch triggers that pipeline, and all of them converge on the same downstream environments. The worked example is `arch-db`; its three wrappers are in [`examples/arch-db/`](./examples/arch-db/).

| Lane (DBmaestro env type) | Environments | Role |
|---|---|---|
| Dev | one per stream, each on its own branch (`dev01`, `dev02`, `dev03`) | Sandbox source-control architecture; its pushes trigger the stream's pipeline; not a pipeline target |
| Release Source | `rs` | Repository-connected source for every CustomBuild (`sourceEnvName: 'rs'`); never deployed to |
| QA | `qa01`, `qa02`, `qa03` | One per stream |
| UAT | `stg` | Shared |
| Pre_Prod | `prod` | Shared |
| Prod | `trn` | Shared, last lane, Review Package gate |

| Dev branch | Pipeline file | QA | Trigger |
|---|---|---|---|
| `dev01` | `arch-db-dev01.yml` | `qa01` | push to `dev01` |
| `dev02` | `arch-db-dev02.yml` | `qa02` | push to `dev02` |
| `dev03` | `arch-db-dev03.yml` | `qa03` | push to `dev03` |

**Trigger.** Each Dev environment has its own `devNN` branch, and every push to that branch triggers that environment's pipeline only (`trigger: branches: include: [ devNN ]`). A push is a check-in from the DBmaestro Source Control client into the branch, a `git push`, or a merge into it, such as a merge forward from another branch. The other pipelines don't run. If changes must be reviewed before they reach QA, add a branch policy that requires a pull request; the run then starts when the pull request completes.

**Why `sourceEnvName: 'rs'` and `sourceBranchName`.** In a Sandbox project DBmaestro doesn't tie a branch to an environment, so the template names the branch itself. `rs` provides the repository; `sourceBranchName` names the Dev environment's branch (`devNN`); the commit hash selects the exact revision that was pushed.

**Live promotion.** Only the stream's QA environment is built from the repository. Every later target is built from the previous environment's live schema (`sourceEnv`): stg from qaNN, prod from stg, trn from prod. What goes to stg is exactly what was tested in QA, not a fresh comparison against Git. Before each live build the template checks that the source environment received no other deployment through DBmaestro since this run upgraded it (it reads the activity log at the end of the source's Upgrade stage and again before the build). Changes made directly in a database, outside DBmaestro, are not detected: live promotion carries them forward. This was accepted for `arch-db`; a commit-vs-live comparison of the QA environment before promotion could be added if needed.

**Shared environments and `mergeForwardCheck`.** A state-based build makes the target match the commit. If `dev01` deployed a change to `stg` and `dev02` has never merged `dev01`, the `dev02` package for `stg` would silently remove that change. With `mergeForwardCheck: true` the template guards against this:

1. **Before the build**, it reads the project's activity log (`-GetActivities`, last 1000 entries), takes the newest successful deployment to the target whose package is named `<hash>-<env>` (built by this workflow; recorded as `AdHoc_<hash>-<env>_Upgrade_<timestamp>`, or `AdHoc_<hash>-<env> (Rev. N)_Upgrade_<timestamp>` when a re-run for the same commit built that package name again), and runs `git merge-base --is-ancestor <hash> HEAD`. If the commit isn't contained, the stage fails with "Merge forward first". The stream merges that branch into its own with an ordinary Git merge (no Source Control client step in a Sandbox project), retests in its QA, and runs again. If no package from this workflow has reached the target yet, the check is skipped with a warning.
2. **Before the upgrade**, it reads the activity log again and fails if anything was deployed to the target since the build, because the package would no longer match the live schema. This covers two pipelines reaching the same shared environment at the same time; an ADO *Exclusive lock* check is not needed for correctness.

`-GetEnvPackages` is not used: it doesn't list packages run with `-RunPackageAsAdHoc` (verified on DOP 26.4.0.14324), so it would always report an empty environment.

`rs` is never a target: no build reads its schema and no deployment depends on it. It stays in the project because DBmaestro requires a Release Source environment. Don't run DBmaestro's standard Build (Latest Revision or Tasks) on such a project: those compare against `rs`, which this workflow never updates.

**ADO environments to create** (each with an Approval check): `qa01-pre-approval`, `qa02-pre-approval`, `qa03-pre-approval`, `stg-pre-approval`, `prod-pre-approval`, `trn-pre-approval`, `trn-review-package`. Add the names to the `$environments` list in `create-environments.ps1` to create them the same way as the Example ones.

**Per-pipeline setup.** Each of the three pipelines needs:

- the YAML file on its own `devNN` branch (ADO reads a CI-triggered pipeline's YAML from the branch that was pushed). The three files can live on all three branches; the `/*.yml` exclusion keeps edits to them from starting a run.
- the pipeline variable `DBMAESTRO_SERVER` (for example `dop.dbmaestro.local:8017`) and the authentication variables: `DBMAESTRO_CLIENT_ID` plus the secret `DBMAESTRO_CLIENT_SECRET` for a DOP 26.4 OIDC automation user, or `DBMAESTRO_ACCESS_TOKEN_FILE_PATH` for a token file (README section 2). The template reads them but doesn't define them.
- permission to use the seven ADO environments, the agent pool and the GitHub service connection.

**Token file** (only without an automation user). Create `agentcli.props` on the agent machine with `java -jar DBmaestroAgent.jar -Login -Server <server> -AuthType DBmaestroAccount -UserName <user> -Password <password> -AccessTokenFilePath <folder>`. Other commands given credentials and `-AccessTokenFilePath` don't write it. A token file written for an older DOP installation can stop working after an upgrade ("Decrypt failed: Decrypted value is not a valid JWT"); run `-Login` again.

**A merge forward that changes no files doesn't start a run.** ADO's path filter needs at least one changed file outside `/*.yml`. When the merged branch brings nothing new (for example the same change was already made on both branches), run the pipeline manually.

**Tested end to end** in Azure DevOps against DOP 26.4.0.14324 (`arch-db`, Example project): a push to `dev01` deployed `qa01` to `trn`. A push to `dev02` deployed `qa02` and was then stopped at `stg` with "Merge forward first … origin/dev01". After `dev01` was merged into `dev02`, the run passed every check, deployed `stg` to `trn`, and skipped `qa02` with "Nothing to deploy" because qa02 already matched. Live promotion was tested the same way: with no other deployment in between, stg was built from qa02 live, prod from stg and trn from prod. When another package was deployed to stg after the run upgraded it, the prod build stopped at "Confirm stg unchanged since its upgrade" with "stg changed since this run upgraded it" and nothing reached prod.

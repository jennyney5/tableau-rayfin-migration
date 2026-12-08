# Tableau to Rayfin migration

An accuracy-first skill for recreating Tableau reports as Rayfin apps backed by
Microsoft Fabric, with independent validation of data, calculations and behavior.

## Choose Your Workflow

This repository contains two separate skills sharing versioned inventory tooling:

| Goal | Skill | Cloud access |
|---|---|---|
| Assess a Tableau Cloud site's accessible workbooks | [Cloud quickstart](#cloud-customer-quickstart) | Read and workbook-download permission required |
| Assess TWBX readiness and explain blockers | [tableau-migration-evaluation](.github/skills/tableau-migration-evaluation/SKILL.md) | Not required for local evaluation |
| Recreate a workbook and validate the result | [tableau-rayfin-migration](.github/skills/tableau-rayfin-migration/SKILL.md) | Explicit source/target authorization required |

Evaluation does not initiate migration, create apps/models, or require migration
acceptance evidence. The versioned profile differentiates supported agent work
(category 1), required human steps (2), and explicit unsupported requirements under
approved target constraints (3). Unknown capabilities remain undetermined.
These are readiness predictions, not guarantees of migration parity.

After installing the helpers below, evaluate a private TWBX or directory:

```powershell
.\.venv\Scripts\python.exe migration-evaluation/evaluator.py evaluate --input "C:\private-input\Sample Workbook.twbx" --output migration-evaluation/runs/sample-001
```

Or ask Copilot: "Use tableau-migration-evaluation to assess these TWBX files.
Do not migrate anything." See the [evaluation README](migration-evaluation/README.md)
for Public example downloads, output interpretation and customer ZIP packaging.
Generated runs are ignored by Git but can still contain sensitive source metadata.

## Cloud Customer Quickstart

1. Open the repository or complete extracted customer bundle in VS Code. Install
  Python 3.12+ and the [helper dependencies](#install-the-optional-helpers) first.
2. Create a private folder outside the repo. Use
  [cloud-config.example.json](migration-evaluation/cloud-config.example.json) to
  create your private config with your Tableau HTTPS origin, site content URL slug
  and PAT name. Obtain permission to list and download the intended workbooks.
  Never put the PAT secret in JSON, chat or source control.
3. In your own interactive Windows terminal, store the PAT using hidden input:

```powershell
.\.venv\Scripts\python.exe migration-evaluation/cloud.py configure --config "C:\TableauPrivate\cloud-config.json"
```

4. Run evaluation into a new private output directory:

The detailed API workflow automatically
discovers accessible workbooks and downloads definitions without requesting extracts:

```powershell
.\.venv\Scripts\python.exe migration-evaluation/cloud.py evaluate --config "C:\TableauPrivate\cloud-config.json" --output "C:\TableauPrivate\runs\cloud-001"
```

See [Cloud setup and limitations](migration-evaluation/README.md#tableau-cloud-detailed-site-evaluation)
for secure PAT configuration. Scope is content visible to the identity in one site.
Read `cloud-summary.md` and the linked workbook reports. Unknown detected features
remain **Undetermined**, not automatically supported or unsupported. Exit 1 means
partial processing; inspect failures before treating the inventory as assessed.

Downloads and derived reports are retained and may contain sensitive content, even
when extracts were not requested. Use customer-approved storage and retention;
delete the entire private run directory when no longer needed. No migration or
deployment occurs. Metadata-only screening is not part of this workflow.

## What is included

- The reusable [migration skill](.github/skills/tableau-rayfin-migration/SKILL.md)
  and seven on-demand reference guides, including app bootstrap, dependency setup and browser
  validation options.
- A separate evaluation skill, local evaluator, schemas, capability profile,
  seven-family blocker guidance, Public candidate catalog and customer ZIP builder.
- Generic Python helpers for TWBX inventory, Hyper profiling, authenticated
  Tableau worksheet exports and typed CSV reconciliation.
- Synthetic, offline tests and placeholder-only configuration templates.

No source reports, customer data, credentials, deployed apps, cloud resource
identities, discrepancy ledgers or migration evidence are included.

The skill guides the entire workflow: source discovery, independent references,
Fabric ingestion and semantic modeling, Rayfin implementation, deployment and
layered acceptance. The helpers do **not** automatically compile Tableau formulas,
stage arbitrary reports into Fabric or generate/deploy complete apps.
Report-specific adapters and acceptance scenarios must be reviewed separately.

## Use the skill

Use an assistant that supports repository skills under `.github/skills`, or copy
the entire `tableau-rayfin-migration` skill directory, including `references`,
into your assistant's supported skill location.

Example request:

> Use tableau-rayfin-migration to recreate this Tableau workbook as a Rayfin app
> backed by Fabric. Establish independent references, preserve calculations and
> filter scope, and report discrepancies before accepting the migration.

### Skill dependencies

The migration skill declares external dependencies; it does not automatically
install or vendor their contents. Follow the
[dependency contract](.github/skills/tableau-rayfin-migration/references/DEPENDENCIES.md)
before the affected phase:

- `fabric-cli` for Fabric services and `semantic-model-authoring` for model work.
- The app's version-matched Rayfin guidance for connectors, analytics, schema
  discovery, DAX/query design, visuals/interactions, design, validation and deployment.
- Conditional specialist skills: `dax`, `powerbi-report-cli` for native PBIR,
  `docx` for Word inputs/outputs, and `skill-author` for maintaining this skill.

Obtain external skills through an approved distribution and record the resolved
versions/locations. Missing dependencies block the affected phase, not silently
weaken acceptance. The evaluation-only workflow does not require these migration
dependencies. Cloud writes and publication still require explicit authorization.

### Create the first Rayfin app

An existing app is not required. Follow
[Rayfin bootstrap](.github/skills/tableau-rayfin-migration/references/RAYFIN_BOOTSTRAP.md)
to install project-local `@microsoft/rayfin-cli@2.0.1` using the approved feed,
verify Node/template/flags, and scaffold `blankapp` with Fabric authentication.
The guide gives the complete init command and explains package-access blockers,
cloud-write boundaries and the handoff to generated `AGENTS.md` and
`capability-router` guidance.

### Browser validation options

**Visual and interaction validation is mandatory for an end-to-end migration.**
The agent must continue from deployment into authorized validation without a
second "continue" prompt. Playwright and Computer Use are execution choices,
not alternatives to performing the checks. A build, live URL or numerical pass
alone is not completion.

Completion requires independent source references, matched-state inspection of
every required deployed visual, hover/tooltip and interaction checks, persisted
coverage/evidence and resolved or explicitly accepted differences. Missing access
or tooling produces an **incomplete / blocked** outcome with the exact next
required action, not "validation available on request." Evaluation-only and
export-only tasks remain scoped to their requested work.

Use [Playwright or Computer Use](.github/skills/tableau-rayfin-migration/references/BROWSER_VALIDATION.md)
against the same approved runtime scenarios. Prefer project-local, versioned
Playwright tests for repeatability; Playwright MCP is an optional interactive
route. Computer Use is an alternative when the host provides approved desktop
control, with explicit observed/unverified coverage. A hybrid route is supported.

No generic browser suite or browser-control integration is bundled. Author
app-specific assertions and protect sign-in state, traces and screenshots.
Neither route replaces Tableau API references or independent calculation checks;
target screenshot baselines establish regressions, not Tableau parity.

Migration intake must explicitly resolve Tableau Cloud/Server source access
before implementation: hosted workbook/view identity, PAT name (never the secret),
permitted export/download scope and an approved source-browser capture route.
A local TWBX or Public link alone is not sufficient. Missing access requires
an explicit limited-scope decision, not a silently skipped source comparison.

Visual/interaction acceptance includes per-visual source-versus-target hover
and tooltip checks: enabled/disabled states, fields/calculated values and formats,
viz-in-tooltip, hover actions/highlights, dismissal and changed-filter scope.
Missing features or fixed-panel substitutions must be disclosed and reviewed;
a tooltip that merely appears is not a parity pass.

The engineering, export and validation references also include generalized
lessons from the migrations: captured-model forecast/refit boundaries, physical
row multiplicity, LOD/window/filter/blank semantics, export routing, transport
precision, and assertions against actual formatted chart rendering. No
report-specific adapters, identities or private acceptance evidence are included.

## Install the optional helpers

Python 3.12 or later is required. Tableau Hyper API must support the selected
platform. The pinned Windows environment uses Python 3.12:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.windows.lock
.\.venv\Scripts\python.exe -m pip install --no-deps -e .
```

For another supported platform, create an appropriate environment and install
the declared dependencies with `python -m pip install -e ".[dev]"`.
The Windows lock is not a cross-platform lock.

## Inventory and profile a workbook

```powershell
.\.venv\Scripts\tableau-migration.exe audit `
  --input "C:\private-input\Sample Workbook.twbx" `
  --output "C:\private-evidence\sample-audit-001"
```

Use a new evidence directory for each run. Audit completion is **not** numerical
certification. Inventories contain source definitions; even aggregate profiles
can be sensitive. Keep inputs and generated outputs outside this public repo.

## Capture independent Tableau references

Copy `migration\tableau-export.sample.json` into a private working directory.
Replace its placeholders with the approved hosted workbook identity, original
package path/hash, PAT name and explicit scenarios. Relative source paths resolve
from the configuration file's directory. Never put a PAT secret into the file.

In your own interactive Windows terminal:

```powershell
.\.venv\Scripts\python.exe -m tableau_migration.tableau_export configure `
  --config "C:\private-config\tableau-export.json"
.\.venv\Scripts\python.exe -m tableau_migration.tableau_export capture `
  --config "C:\private-config\tableau-export.json" `
  --output "C:\private-evidence\sample-tableau-001"
```

The setup prompt stores the PAT in Windows Credential Manager. For CI or other
supported platforms, inject `TABLEAU_TOKEN_NAME` and `TABLEAU_TOKEN_SECRET` through
a protected secret store; never echo or commit them.

Capture uses approved Tableau Cloud/Server access, not Tableau Public. It does
not upload, refresh or publish workbooks, expose hidden views, or change
permissions. Missing sheets/states remain explicit gaps. Read the
[export guide](.github/skills/tableau-rayfin-migration/references/TABLEAU_EXPORTS.md)
for API-version, effective-state, export-precision and empty-result limitations.

## Compare independently captured results

Copy `migration\compare-contract.example.json` into private evidence storage.
Replace every placeholder with the actual hashes, source identity, state,
full-grain keys and column rules for two separately captured exports.

```powershell
.\.venv\Scripts\tableau-migration.exe compare `
  --contract "C:\private-evidence\contract.json" `
  --output "C:\private-evidence\comparison.json"
```

Comparison returns 0 for agreement, 1 for differences and 2 for invalid input or
processing errors. It covers only the declared worksheet/scenario. Exact rows
or query results do not prove browser interactions, viewer access or complete
migration parity. See the
[validation contract](.github/skills/tableau-rayfin-migration/references/VALIDATION_CONTRACT.md).

## Tests

```powershell
.\.venv\Scripts\python.exe -m pytest -q -p no:cacheprovider
```

Tests generate synthetic workbooks/extracts or mock Tableau REST responses;
they require no Tableau/Fabric account and perform no cloud writes. Hyper
profiling tests start the locally installed Hyper runtime.

## Publication boundaries

App-specific implementations, identifiers and debugging histories belong in each
app's private project/runbook, not in this reusable skill. Do not commit TWB/TWBX,
Hyper, raw CSVs, exports, evidence, credentials or private configuration. Ignore
rules are a guardrail, not a substitute for reviewing the exact staged files.

# Skill dependencies and setup

This is the migration skill's dependency contract. It is not a package-manager
manifest: assistants do not share a standard transitive skill installer.
Installing this repository does not install these external skills, grant cloud
access, or provide desktop/browser control. Do not copy third-party or restricted
skill contents into this repository.

## Required and conditional skills

| Dependency | Required when | Responsibility and source |
|---|---|---|
| `fabric-cli` | Using Fabric services | Fabric resource, ingestion, query and operational guidance; obtain through an approved Fabric skills distribution. The `fab` executable is a separate dependency. |
| `semantic-model-authoring` | Creating, changing or inspecting the semantic model | Model, relationships, DAX, Direct Lake and deployment ownership; install through an approved skills distribution. Discover connected modeling MCP where available and follow the skill's deployment exception. |
| Rayfin-generated guidance listed below | Building, querying, validating or deploying the Rayfin app | Use the selected app's generated skills and installed version-matched documentation, not a globally copied snapshot. |
| `dax` | DAX investigation or performance work requires its specialist guidance | Supplemental to model ownership and Rayfin `dax-authoring`; obtain from the approved semantic-model skills distribution. It does not certify Tableau equivalence. |
| `powerbi-report-cli` | Native PBIR/report planning or authoring is in scope | Conditional alternate-target support, not required for a Rayfin-only app. Obtain through the approved Power BI report skills distribution. |
| `docx` | A Word document is an input or requested deliverable | Document intake/output only; not a migration runtime dependency. |
| `skill-author` | Maintaining this reusable skill | Authoring support, not required to run migrations. Its shared reflection protocol is optional when unavailable, as specified in SKILL.md. |

The separate `tableau-migration-evaluation` skill is bundled for readiness
assessment. It is not a prerequisite for executing an already authorized
migration, and evaluation must not trigger migration/cloud writes.

## Rayfin-generated dependencies

For a new app, start with [Rayfin bootstrap](RAYFIN_BOOTSTRAP.md): it supplies
the CLI package/feed, pinned version, supported runtime and init command.
Generated guidance is an output of that step, not its prerequisite.

Read the generated `AGENTS.md` and `capability-router` first. Follow that installed
version's routing and names; a name absent in a newer version is not permission
to invent a file or silently use old guidance.

| Phase | Guidance used in the migration workflow |
|---|---|
| Live connection and model discovery | `connectors` or `rayfin-connectors`, `analytics`, `schema-discovery` |
| Backend/query implementation | `dax-authoring`, `query-design` |
| UI and visual behavior | `app-design`, `visuals`, `visual-interactivity` |
| Acceptance and publication | `app-validation`, `app-deployment` |

Apply needed capability packs serially using the installed CLI instructions.
Do not reapply existing packs or replace preserved configuration. Skills and
packs are related but distinct: reading a skill does not install its libraries.
If guidance is missing, resolve the supported package/feed/version with the
owner; do not download guessed packages or vendor proprietary files.

## Browser dependency: choose a route

| Route | Required capability | Setup boundary |
|---|---|---|
| Playwright tests | Project-local Playwright test runner and supported browser | Use the app's existing runner if present; otherwise add the approved dependency and lockfile, then install the matching browser through the approved channel. Commit tests, not browser binaries or sign-in state. |
| Interactive Playwright | An approved Playwright MCP or host browser integration | Discover available tools and permissions. Interactive exploration is not a persisted test suite. |
| Computer Use | A host-provided desktop-control integration and native approvals | Availability depends on the client/integration, not just the language model. No particular Copilot, Cursor or Claude desktop tool is assumed. |
| Hybrid | Both approved capabilities | Record which route exercised each scenario; do not double-count coverage or switch routes to bypass a refusal. |

Playwright MCP supports multiple clients, including Cursor and Claude Code.
An assistant with shell access can also run the same saved Playwright suite
without MCP. Neither option implies permission to access an existing browser
profile. Follow [Browser validation](BROWSER_VALIDATION.md) for the common gates.

Official setup references:

- [Playwright test runner](https://playwright.dev/docs/intro)
- [Playwright MCP](https://playwright.dev/docs/getting-started-mcp)
- [Fabric CLI](https://microsoft.github.io/fabric-cli/)

## Preflight and reproducibility

Before cloud or browser work, record a nonsecret dependency inventory in the
private run evidence: skill/provider and resolved location, CLI/package versions,
lockfile or dependency hashes, selected validation route, browser/version and
missing capabilities. Skill names alone do not prove availability.

Confirm the assistant can read the required skill guidance, run the selected
tools, reach the approved source/target and obtain the necessary native approvals.
For unknown installation sources, request the owner's approved distribution;
this repository does not supply an installer for Fabric/modeling skills.
Do not weaken TLS, change global registries/authentication or enable plaintext
credential storage to make a preflight pass.

Fail closed at the affected phase if a required dependency is unavailable.
Equivalent reviewed tooling can satisfy a capability only with an explicit
record of the replacement and its limitations; do not imply that copying this
skill alone reproduces the completed migrations.

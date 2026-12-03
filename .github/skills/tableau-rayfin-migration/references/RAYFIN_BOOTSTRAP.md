# Bootstrap a new Rayfin app

Use this route when no generated app exists. Do not require `AGENTS.md` or
`capability-router` before scaffolding: generating them is the purpose of this
step. If an app already exists, inspect its identity, configuration, lockfile
and generated guidance instead of running init over it.

## Known baseline and package access

The migration baseline is `@microsoft/rayfin-cli@2.0.1`, using the built-in
`blankapp` template. Node 24 was used for the migrations. Use a supported Node 24
release for this baseline and check the generated app's own engine requirements.
The CLI package accepts Node 20, 22 or 24, but its generated app/dependencies can
have a higher minimum. Do not assume any Node version above 20 is compatible.

The package feed used was `https://packagefeedproxy.microsoft.io/npm/`.
This is an environment-specific access route, not a promise of public or
cross-tenant access. Use it only where organization policy permits. If access
is denied, request the Rayfin owner's approved feed and entitlement; never
disable TLS, use another identity to bypass a denial, or guess package versions.

Confirm package availability without installing or signing into Fabric:

```powershell
node --version
npm --version
npm view @microsoft/rayfin-cli@2.0.1 version engines --registry=https://packagefeedproxy.microsoft.io/npm/
```

The package/version/feed metadata was rechecked on 3 December 2026. A complete
new scaffold was previously created successfully with this version; that does
not prove dependency restoration in every clean environment. A newer approved
Rayfin release requires its own documented template/flag/version checks.

## Install a project-local bootstrap CLI

From an approved development parent directory, choose unused folder names.
Do not install into the reusable migration-skill repository or an existing app.
The following PowerShell example creates a separate bootstrap tool directory:

```powershell
New-Item -ItemType Directory -Path rayfin-bootstrap
Set-Location rayfin-bootstrap
npm init -y
npm install --save-dev --save-exact @microsoft/rayfin-cli@2.0.1 --registry=https://packagefeedproxy.microsoft.io/npm/
```

Run commands individually and stop on failure. Retain the bootstrap lockfile
and installation logs in the approved development area. Permit reviewed native
dependency installation scripts: skipping them can leave the Windows encrypted
credential store unusable. Never enable plaintext credential fallback.

The CLI package exposes the `rayfin` executable. Invoke this installed copy
directly so `npx` cannot silently fetch a different release:

```powershell
node .\node_modules\@microsoft\rayfin-cli\scripts\main --version
node .\node_modules\@microsoft\rayfin-cli\scripts\main init --help
node .\node_modules\@microsoft\rayfin-cli\scripts\main init --list-templates
```

Confirm version `2.0.1`, template `blankapp` and the flags below. If a command
hangs, fails or reports different options, stop and retain the actual output;
do not treat a help/metadata check as a successful scaffold.

## Scaffold the app

Replace the example directory/project names and `<approved-workspace-id>`.
Use an explicitly selected Fabric workspace, not a resource ID from a previous
migration. Review `login --help` and use the CLI's approved interactive login if
authentication is required; do not collect credentials in chat.

```powershell
$previousRegistry = $env:npm_config_registry
try {
    $env:npm_config_registry = "https://packagefeedproxy.microsoft.io/npm/"
    node .\node_modules\@microsoft\rayfin-cli\scripts\main init ..\sample-migration-app --template blankapp --project-name sample-migration-app --services auth --auth-methods fabric --workspace-id "<approved-workspace-id>" --json
    if ($LASTEXITCODE -ne 0) { throw "Rayfin init failed; inspect retained output." }
} finally {
    $env:npm_config_registry = $previousRegistry
}
```

The temporary process-local registry setting is inherited by npm child
processes, including template dependency restoration; it does not change global
npm configuration. An existing `@microsoft:registry` scope override can take
precedence: inspect nonsecret project configuration and resolve that override
through approved project-local settings before running the example.

This is the pinned equivalent of the scaffolding route used in the migrations.
It installs dependencies and synchronizes the generated project; wait for its
final result before editing generated files. The workspace flag can trigger
authenticated resource discovery and seed deployment metadata. It is not
permission to create, overwrite or deploy a cloud item. Resolve any existing
identity collision before subsequent writes; never use `--overwrite` as recovery.

Starting with `auth` only avoids declaring an unnecessary app database,
storage or Functions service. A semantic-model connector and analytics/visual
packs are added after scaffolding through generated guidance. The source store
and semantic model remain separately designed, authorized resources.

Do not run `npm run dev`, `rayfin dev` or `rayfin up` just to check the scaffold:
development can provision a Fabric backend and deployment writes cloud state.
Those commands require the migration's approved cloud-write boundary.

## Handoff to generated guidance

In the new app directory:

1. Inspect `README.md`, `AGENTS.md`, `.agents\skills\capability-router\SKILL.md`,
   `package.json`, the lockfile and `rayfin\rayfin.yml`. Verify the intended
   project identity, Fabric authentication, protected assets and disabled
   password authentication. Do not assume scaffolder success proves those facts.
2. Read version-matched docs in
   `node_modules\@microsoft\rayfin-guide\assets\docs`, particularly
   `cli\installation.md`, `cli\quickstart.md` and
   `getting-started\create-app-with-cli.md`. The bootstrap CLI also contains
   its version-matched guide dependency if app restoration is incomplete.
3. Follow the capability router to install needed connectors, analytics and
   visuals packs serially. Preserve configuration and pin a compatible package
   family; do not silently mix releases to solve a missing package.
4. Verify actual dependency restoration and generated skill availability before
   implementation. Discover supported check scripts from the generated manifest.
   Record the CLI, runtime, package/feed and lockfile identities in run evidence.

If generated guidance or a dependency is missing, report the exact failed step.
For app restoration through a nondefault approved feed, configure only that
project's npm registry/scope settings, never global settings; protect any
credential-bearing configuration and do not commit it. The CLI's one-time
`--registry` install option does not configure future generated-app installs.

## Other documented entry point

The installed Rayfin installation guide also documents
`npm create @microsoft/rayfin@latest my-app`. It is not the pinned reproducibility
route above: `latest` can change package and template behavior. Use it only after
approving and recording the resolved version and checking its own documentation.
Docker is listed for local development; follow the selected version's actual
service prerequisites rather than assuming it is needed for metadata inspection.

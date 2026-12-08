# Browser validation: Playwright or Computer Use

## Required execution and completion checklist

Visual/interaction validation is mandatory for end-to-end migration completion.
The options below select the execution tool; they do not make validation optional.
Schedule source capture and deployed target checks in the initial plan. Continue
from deployment to these checks without waiting for a second user prompt when
already authorized. Do not stop at an app URL, static spec validation, passing
unit tests or a single landing-page screenshot.

Before reporting completion, persist a private visual/interaction ledger and
evidence index containing all of the following:

1. **Coverage:** enumerate every migrated page, used worksheet/visual and
   tooltip-only view, required saved/changed states and interactions. Track each
   as pending, pass, fail, blocked, unverified, source-evidenced not applicable,
   or owner-accepted deviation. A representative probe must identify what it
   covers; it cannot silently stand in for unobserved visuals or overrides.
2. **Independent source:** bind source images and observed interaction
   expectations to the workbook version, state and mark identity. Reuse valid
   independent captures when available; otherwise capture them through the
   approved source route. XML, CSV and target screenshots alone are insufficient.
3. **Rendered target:** inspect the actual deployed version for every required
   visual/state. Compare layout, chart type, axes/domains, ordering, marks,
   legends, labels, colors, formatting, reference lines, clipping and missing
   content with the source. Save matched-state screenshots and explicit
   expected/observed findings; screenshot creation without comparison is not
   validation. Use rendered inspection and/or meaningful visual assertions,
   not a screenshot file-existence assertion.
4. **Interactions:** execute the per-visual hover/tooltip checklist below,
   filter/action scope, parameter changes, drills/navigation, empty/reset states,
   and required reload/viewer/responsive scenarios. Verify settled outcomes and
   repeated full-density transitions, not only successful input actions.
5. **Resolution:** record differences with evidence and disposition. Fix
   in-scope defects, redeploy when needed, then rerun affected checks against the
   final build. Prior-version screenshots cannot certify a changed deployment.
   Explicitly accepted deviations remain deviations, not identical parity.
6. **Decision:** retain source/target version bindings, route, browser/viewport,
   scenario outcomes, evidence paths and unresolved issues in the release
   record. No required item may remain pending, failed, blocked or unverified
   for a completed migration. A not-applicable status needs source evidence;
   a deviation needs explicit owner acceptance, not an agent assumption.

If blocked by authentication, missing tools, inaccessible source evidence or a
failed required scenario, ask for the specific necessary input/approval or report
the concrete blocker. Keep the migration incomplete; do not turn missing
validation into an optional recommendation, silently reduce scope or claim
completion. Respect user pauses and refusals, leaving the unfinished gates
explicit. Do not change permissions or cross tool restrictions to finish a check.

Choose the route for the task's approved scenarios before acceptance.
Playwright is preferred for repeatable browser checks. Computer Use is an
alternative for approved desktop inspection or when a supported browser runner
is unavailable. A hybrid route is valid if scenario coverage stays explicit.
Neither route replaces independent Tableau exports, physical-data comparison,
deployed model checks or actual app-query validation.

This reference defines options and evidence requirements; the repository does
not include a generic runnable suite for arbitrary migrated dashboards.
Workbook-specific selectors, expected states and assertions must be authored
in the target app. Do not claim prior migrations have passed Playwright merely
because this route is now documented.

## Common acceptance contract

1. Bind the run to the immutable source reference, deployed app/build, model,
   query implementation and scenario IDs. Keep records and images in approved
   private storage outside the reusable repository.
2. Observe the protected sign-in gate without exposing business content.
   Use only the approved identity and authorized interactive sign-in or an
   approved test-identity flow. Do not automate MFA approval or defeat tenant
   policy. Stop on access denial.
3. Exercise defaults, discriminating filter/parameter intersections, drill and
   navigation scope, empty results, reset, tooltips and required chart domains.
   Assert actual settled outcomes, not just successful clicks or a requested
   parameter value. Include changed-dependent-output assertions.
4. Verify loading completion, visible error handling, labels/formatting,
   rendering and repeated full-density transitions. Test the agreed viewport
   sizes, refresh and representative viewer identity separately.
5. Capture expected versus observed results, route/tool, browser/version,
   viewport, timestamps and status for each scenario. Record unobserved console,
   accessibility, mobile, session and viewer checks as unverified, not passed.

If a gate is unavailable, obtain a scope decision or leave it blocked. Successful
browser acceptance does not erase numerical residuals or certify missing states.

## Required per-visual hover and tooltip validation

Create a worksheet/visual interaction inventory before implementing target
behavior. Inspect source definitions and observe the source at declared states,
or use independent versioned source interaction evidence. A static screenshot,
CSV export or retained tooltip field alone does not establish hover behavior.
Cover every distinct visual/interaction type and worksheet-specific override;
do not infer all tooltip coverage from one working chart.

For each used worksheet/visual, record and compare:

| Check | Required source-versus-target observation |
|---|---|
| Trigger and enabled state | Hover, selection or other actual trigger; source-disabled tooltips remain absent, including automatic crosshair/default library tooltips. |
| Content and mark identity | Title, all source tooltip fields, labels, calculated values, units, date/number/percentage formatting, null/zero handling and the full mark/series key. No stale content from the previously hovered mark. |
| Embedded content | Viz-in-tooltip sheet(s), their filter/grain/parameter scope, loading and empty/error behavior. A generic text tooltip is not equivalent to an embedded chart. |
| Actions and highlighting | Hover-triggered highlight/filter actions, affected versus unaffected sheets, legend/series hover and tooltip links/commands when present. Distinguish hover from click/select behavior. |
| Lifecycle and usability | Move between discriminating marks, leave the mark/visual, clear selection where relevant, and verify dismissal/reset. Check clipping/occlusion near viewport edges and that tooltip behavior does not block intended controls. |
| Changed states | Repeat representative probes after filters, parameters and drill/navigation changes, including multi-series/layered marks and empty/null cases where present. Verify dependent values and scope, not just tooltip visibility. |

Capture source and target evidence at matching mark keys and states, including
screenshots with the tooltip visible and assertions/observations of content and
action outcomes. Numerical tooltip values use the same independent comparison
and precision rules as chart measures. Offscreen support worksheets used only
in tooltips remain part of the dependency and coverage inventory.

In Playwright, explicitly hover the intended mark with a stable supported
locator, wait for the expected tooltip/action result and assert its actual
content. For canvas or inaccessible marks, use a supported, verified hit target
and record its mark identity; do not pretend a wrapper hover proves mark-level
behavior. Use screenshots and renderer/data evidence where DOM assertions are
insufficient. In Computer Use, observe the same mark transitions and outcomes
through the approved tool and retain equivalent scenario evidence.

Record each feature as pass, fail, unverified, not applicable with source
evidence, or owner-accepted deviation. If a source feature cannot be recreated,
name it explicitly (for example, replaced viz-in-tooltip or unavailable tooltip
action) and obtain approval for the changed interaction. Do not silently omit
it, substitute a fixed panel, or certify full parity from default chart hovers.
Missing required source evidence or a failing required hover/tooltip scenario
blocks the corresponding visual/interaction acceptance gate.

## Option A: Playwright

Use the app's installed validation guidance and runner conventions. Add a
project-local suite and locked dependencies only when authorized; do not install
a global browser server or alter a shared profile to run tests.

- Use role/label selectors and stable, intentional test IDs where necessary.
  Avoid screen coordinates and brittle generated CSS selectors.
- Wait for explicit app readiness and expected results using web-first
  assertions or supported response/locator conditions; arbitrary sleeps and
  network-idle alone are not proof that charts finished rendering.
- Compare UI output to independent, reviewed scenario expectations. Keep
  model/query checks distinct: a matching API payload does not prove that the
  correct mark, label or filter state painted.
- Observe page errors, console diagnostics and failed/unsuccessful network
  responses. Use reviewed expectations for known diagnostics; never suppress
  unexpected failures with broad ignores. Retain safe summaries rather than
  credential-bearing bodies/headers.
- Fix viewport, browser, fonts and other rendering inputs for screenshot
  comparisons. Document any masks and image-difference thresholds explicitly;
  never mask a business mark or auto-update baselines to make a failure pass.
- Assert SVG/accessible chart content when available. Canvas or transformed
  charts can require screenshot review plus supported renderer checks with
  actual app datasets. Do not assume DOM text covers every painted mark.
- Test browser refresh/session restoration and viewer permissions explicitly.
  A developer's valid session is not an independent viewer test.
- Run the saved suite against the deployed URL, not only a mocked local app.
  Report skipped scenarios, retries and final failures. Do not treat discovery
  of zero tests as success.

Interactive Playwright MCP can inspect selectors and explore behavior, but the
reproducible deliverable is the committed app-specific test suite and its run
evidence. Record interactive-only checks as such.

### Authentication and artifact safety

Playwright authentication state can contain reusable credentials. Keep it outside
source control, restrict access/retention and refresh it through approved sign-in.
Do not copy browser cookies from an unrelated profile or reuse another identity.
Screenshots, traces, videos, HAR files, reports and downloaded data can expose
source records, tokens and URLs; treat them as sensitive evidence.
Before adding tests to an app, ignore its actual authentication-state, trace,
report and test-result paths and configure approved artifact storage.

Test a fresh viewer or expired-session case only in an authorized isolated
context; never clear the user's shared sign-in to manufacture the scenario.
See [Playwright authentication guidance](https://playwright.dev/docs/auth).

## Option B: Computer Use

Discover the host's available desktop-control tool and read its documentation.
Use approved task-owned windows/tabs, observe current state before actions and
honor native approvals or interruptions. Do not assume tool names, coordinates
or an existing session transfer across clients.

Execute the same scenario matrix and record observations/images after each
settled state. A click completing is not proof of data/filter propagation.
Record console/network checks as unverified unless they were actually available
and inspected through the permitted route. Preserve failures and interruptions.
Do not close unrelated tabs, stop shared processes or reduce source mark counts
to pass responsiveness checks.

Computer Use evidence can support a bounded release, but a manual observation
is not an unattended regression suite. Describe rerun steps and retain exact
coverage. If switching to Playwright would cross a tool restriction, refusal or
approval boundary, stop rather than treating the alternate route as a workaround.

## Baselines and release decisions

Distinguish these three artifacts:

| Baseline | What it establishes |
|---|---|
| Independent Tableau outputs and source images at a declared state | Source reference for numerical, semantic and visual comparison, subject to recorded export precision |
| Reviewed target screenshots | Regression stability of accepted target rendering, not independent Tableau parity |
| Current target query/UI results | Observed behavior of the deployed version being assessed |

Keep pixel differences separate from business-data/calculation differences.
Fonts, maps, custom shapes and engine-specific behavior may need an explicitly
accepted deviation rather than a misleading pixel-equality requirement.
No automatic baseline update, test runner or desktop tool grants certification.
Use the release gates in [Validation contract](VALIDATION_CONTRACT.md).

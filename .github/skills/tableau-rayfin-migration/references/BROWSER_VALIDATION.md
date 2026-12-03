# Browser validation: Playwright or Computer Use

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

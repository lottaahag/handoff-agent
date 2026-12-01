# Project Pulse implementation plan

## Goal, requirements, and proposed choices

Build Mona's polished, lightweight static dashboard so contributors can quickly
understand projects through cards showing name, owner, status, recentActivity,
priority, and a short contributor-friendly summary.

**Confirmed repository requirements:** create `app/index.html`, `app/styles.css`,
`app/project-data.json`, and `.vscode/launch.json`; use a top-level `projects`
array with `name`, `owner`, `status`, `recentActivity`, and `priority` fields.
Provide project cards, status badges, readable spacing, and a runnable
**Run Project Pulse Dashboard** configuration serving `app/` and opening
`index.html`, not a directory listing.

**Proposals requiring agreement, not additional confirmed requirements:** use
plain HTML, CSS, and browser JavaScript without new dependencies; supply three
fictional sample projects unless approved data is available; represent each
summary as a `summary` string; require nonempty strings for all record fields;
use Active / At risk / Complete statuses and High / Medium / Low priorities.
Preserve data order and omit filtering, authentication, and editing.

This document is planning only: it does not implement the app.

## File assignments and responsibilities

| Owner | Exclusive file scope | Responsibilities |
| --- | --- | --- |
| Designer | `app/styles.css` | UI/UX styling, accessibility, responsive design, badges, information hierarchy, readable spacing, and polished cards. Recommend HTML changes to Coder rather than editing overlapping files. |
| Coder | `app/index.html` | Semantic markup, inline rendering JavaScript, safe data rendering, and loading, empty, and error handling. |
| Coder | `app/project-data.json` | Top-level `projects` array; required fields validated as nonempty strings under the proposed contract, plus proposed `summary`. |
| Coder | `.vscode/launch.json` | Runnable preview with strict JSON, supported launch adapter, deterministic server command, readiness detection, and browser opening. |
| Planner | `docs/project-pulse-plan.md` | This implementation plan: phases, dependencies, ownership, risks, and validation expectations. |
| Orchestrator | Coordination only; no implementation files | Agree scopes and interfaces, sequence dependencies, and coordinate integrated verification. |

No other files are assigned. Preserve unrelated work. Do not stage, commit, or
push. `docs/final-handoff.md` belongs to a later, separately assigned exercise
phase; do not create it during implementation under this plan.

## Phase 1 — Agree interfaces before implementation

Orchestrator, Designer, and Coder must agree the schema, selectors, states, and
modifier mapping before parallel work starts:

- JSON is an object containing a `projects` array of records. Validate the
  container, each record, required fields, and nonempty string values; include
  `summary` if the proposal is approved. Surface malformed input explicitly,
  rather than silently dropping invalid records or substituting a blank,
  success-shaped fallback.
- Shared hooks: `.dashboard`, `.project-grid`, `.project-card`,
  `.project-card__title`, `.project-card__owner`, `.project-card__summary`,
  `.project-card__activity`, `.status-badge`, `.priority-badge`, and
  `.dashboard-message`. Agree finite modifiers for loading/empty/error messages
  and known/neutral badge variants before either owner implements them.
- Use semantic headings and textual field labels; status and priority must not
  rely on color alone. Unknown statuses/priorities keep their readable original
  text with neutral styling.
- Map recognized values to allowlisted CSS classes. Render data as text, never
  untrusted `innerHTML` or data-derived class names.

File separation alone is insufficient: the data and selector contract removes
otherwise unresolved dependencies between HTML, JSON, and CSS.

## Phase 2 — Parallel implementation after interface agreement

**Designer:** implement only CSS. Use a responsive grid, polished rounded cards,
`border-radius`, `box-shadow`, clear hierarchy, readable spacing, and sufficient
contrast. Support long text, narrow screens, and browser zoom without clipping.

**Coder:** implement only HTML, JSON, and launch configuration. Use the exact
page title `Project Pulse`, link `styles.css`, and fetch `project-data.json` via
HTTP. Check HTTP status before parsing; distinguish network, JSON parsing, and
schema failures. Render all fields safely with loading, empty, error, and
`noscript` states. Explain that `file://` users must open the HTTP preview.
Keep record order and unknown labels readable.

### Launch contract and early dependency gate

The launch requirements for this plan are:

- Strict JSON; configuration name `Run Project Pulse Dashboard`.
- `cwd`: `${workspaceFolder}/app`.
- Command: `python3 -m http.server 5500`.
- `serverReadyAction` opens `http://localhost:%s/index.html`.
- Deterministic port 5500, forwarded privately in Codespaces; never silently
  substitute a different port.

Coder must resolve launch adapter availability early. The existing devcontainer
declares Copilot/GitHub Actions extensions, not the Python debugger. A JSON
configuration containing a `command` does not prove that the selected adapter
supports launching it. Verify command execution and readiness-triggered browser
opening using the actual adapter. Ensure the readiness pattern captures the
numeric port from actual IPv4/IPv6 output and account for output buffering.

If an adapter or runtime is missing, report the dependency and obtain approval
before modifying unassigned configuration or installing an extension. Detect
port conflicts explicitly. Verify the actual Codespace forwarded browser URL
opens the dashboard, and test server stop/restart without orphan processes.
Python's HTTP server is for development only.

## Phase 3 — Integrate and review

Start only after **both** implementation scopes finish. Orchestrator integrates
the agreed interfaces; Designer performs a read-only visual/accessibility review,
and Coder performs a functional/data/launch review. These read-only reviews can
run in parallel after integration.

Original file owners make corrections. Agree shared interface changes before
coordinated edits; work sequentially when there is overlap or a dependency.

## Phase 4 — Validation and handoff

Record actual results and explicitly list untested items; do not infer runtime,
accessibility, or forwarding success from static checks. Stop the preview when
validation is complete. Preserve unrelated changes and leave all staging,
committing, and pushing to the learner.

### Implementation validation expectations

Run from the repository root:

```bash
python3 --version
python3 -m json.tool app/project-data.json
python3 -m json.tool .vscode/launch.json
git diff --check
git status --short
```

Inspect required fields and the agreed schema beyond JSON syntax. Start the
actual launch configuration before HTTP/browser checks, then verify:

```bash
curl --fail http://localhost:5500/index.html
curl --fail http://localhost:5500/styles.css
curl --fail http://localhost:5500/project-data.json
```

A standalone Python server started from `app/` is diagnostic only; it does not
replace testing the actual **Run Project Pulse Dashboard** launch configuration.

Manual checks:

- Actual launch opens styled `index.html`, not a listing, including through the
  Codespace's private forwarded browser URL. All cards and fields are visible;
  network requests and browser console are clear.
- Desktop and approximately 320px viewport, 200% zoom, accessible headings,
  labels, contrast, and reading order.
- Loading, network/HTTP errors, missing/malformed JSON, invalid schema, empty
  projects, unknown labels, long strings, and HTML-like strings displayed
  literally. Also check no JavaScript and `file://` guidance.
- Use reversible fixtures or browser request overrides for edge cases and
  restore fixtures afterward. Broken input must never appear as blank success.
- Port conflict, adapter/runtime failures, Codespace forwarding, server stop,
  restart, and absence of orphan servers.

### Dependencies and parallel decisions

The sequence is **Phase 1 interface agreement → Designer and Coder in parallel
→ integrated review → validation and handoff**. Parallel implementation requires
disjoint files and no unresolved data dependencies. Read-only reviews may run
in parallel after integration. The server must be ready before HTTP/browser
checks; shared interface changes require sequential agreement before edits.

## Exercise checks and documentation-only validation

Step 2 checks plan existence and these case-insensitive phrases: `Project Pulse`,
`Designer`, `Coder`, `app/index.html`, `app/styles.css`, `app/project-data.json`,
`.vscode/launch.json`, `dependencies`, `parallel`, and `validation`.

Step 3 checks files, phrases, and JSON syntax, not actual runtime behavior,
accessibility, or Codespace forwarding. `scripts/validate-exercise.sh` is
template-maintenance validation, expects learner answer files to be untracked,
and has existing README discrepancies; it is not app acceptance. Do not change
unrelated files to satisfy it.

For saving this plan alone, verify existence, required content, whitespace, and
changed-file scope. No app tests or installations are necessary unless a
repository documentation check specifically requires them.

## Open decisions and research basis

- Use approved project data or approve three fictional examples?
- Approve the proposed vocabulary, `summary` field, and nonempty-string schema?
- Which launch adapter is available, and is extension installation approval
  needed?

Planner's research consulted `.github/project-pulse-brief.md`, `.github/agents/`,
`docs/agent-team.md`, README, exercise step/workflow files, devcontainer/tasks,
the validation script, and official VS Code, Codespaces, Python, and Fetch
documentation.

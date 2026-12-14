# Project Pulse Implementation Plan

## Summary

Project Pulse is a lightweight static contributor dashboard that presents project health in a clear, polished, responsive layout.

The implementation will create:

- `app/index.html` — Dashboard structure and project-card rendering
- `app/styles.css` — Responsive layout, visual design, and accessibility styling
- `app/project-data.json` — Project records
- `.vscode/launch.json` — VS Code launch configuration for local preview

## Goal

Contributors should quickly understand:

- Project names and owners
- Current project status
- Recent activity
- Priority or risk level
- Overall project status through clear visual hierarchy

The dashboard must open directly at `http://localhost:5500/index.html`, rather than displaying a directory listing.

## Implementation Phases

### Phase 1: Data and structure

The Coder will establish the static app foundation.

File assignments:

- `app/project-data.json`
  - Owner: Coder
  - Create a top-level `projects` array.
  - Give every project `name`, `owner`, `status`, `recentActivity`, and `priority`.
  - Use internally consistent status and priority values.
  - Keep data valid JSON and suitable for browser loading.

- `app/index.html`
  - Owner: Coder
  - Use the exact page title **Project Pulse**.
  - Reference `styles.css`.
  - Reference or load `project-data.json`.
  - Provide semantic dashboard containers and accessible project-card markup.
  - Render visible project cards using the `project-card` class.
  - Display status, recent activity, priority, and owner.
  - Include meaningful headings and status labels.
  - Display a readable fallback or error state if project data cannot be loaded.

### Phase 2: Visual design

The Designer owns the dashboard's visual system and will guide `app/styles.css`.

Responsibilities:

- Define the information hierarchy and dashboard layout.
- Style a `.dashboard` container.
- Style each `.project-card` with `border-radius` and `box-shadow`.
- Use clear status badges and priority treatment.
- Provide readable typography and consistent spacing.
- Select accessible text/background contrast.
- Define responsive layouts for mobile, tablet, and desktop.
- Define keyboard focus, hover, and reduced-motion styles.
- Avoid layouts or text sizes that cause horizontal scrolling on normal devices.

The Coder may implement the approved CSS within `app/styles.css`, but the Designer remains responsible for UX and visual decisions. Existing repository patterns should take priority unless they conflict with accessibility or dashboard usability.

### Phase 3: Launch configuration

The Coder will create `.vscode/launch.json`.

Requirements:

- Strict JSON with no comments
- Configuration name: **Run Project Pulse Dashboard**
- Run `python3 -m http.server 5500`
- Set `cwd` to `${workspaceFolder}/app`
- Add `serverReadyAction`
- Open `http://localhost:%s/index.html`
- Ensure the launch opens the dashboard frontend, not a directory root

The launch configuration must not require additional installation steps beyond the existing Python environment.

### Phase 4: Integration

The Orchestrator will integrate the outputs and verify:

- HTML, CSS, JSON, and launch files are connected correctly
- Project cards render from `project-data.json`
- Styling applies to the `.dashboard` and `.project-card` selectors
- No file is changed outside its assigned scope
- Launch behavior and browser preview agree

## Designer Responsibilities

- Dashboard information hierarchy
- Project-card layout and card density
- Status badge and priority visual treatment
- Color, contrast, typography, spacing, and shadow decisions
- Responsive behavior and breakpoints
- Semantic accessibility and keyboard usability
- Interaction and empty/error-state design
- Recommendations for visual validation

## Coder Responsibilities

- Build the semantic HTML structure
- Implement project-data loading and deterministic card rendering
- Populate cards from valid JSON records
- Implement or apply CSS through the assigned stylesheet
- Add explicit browser-data error handling
- Create `.vscode/launch.json`
- Validate JSON and launch configuration syntax
- Run local implementation checks and resolve defects
- Report what changed and remaining risks

## Dependencies

1. `app/project-data.json` must exist before card rendering can be exercised.
2. `app/index.html` depends on `app/project-data.json` and `app/styles.css`.
3. `app/styles.css` depends on the HTML structure and project-card hooks.
4. `.vscode/launch.json` depends on `app/index.html` existing and being usable in `app/`.
5. Responsive and visual validation depends on completed HTML, CSS, and representative project data.
6. Accessibility validation depends on final markup, card structure, and status text.

## Parallel Work Decisions

### Can run in parallel

- Designer may define the visual specification and CSS strategy while the Coder creates `app/project-data.json`.
- Coder may prepare `app/index.html` structure and launch configuration once the data field contract is agreed.
- Designer may prepare responsive and accessibility recommendations independently of launch configuration work.
- JSON and launch configuration syntax checks may run while visual review is prepared.

### Must run sequentially

- `app/project-data.json` should be final or close to final before card rendering is considered complete.
- HTML structure must exist before CSS selectors can be applied and tested reliably.
- HTML and CSS integration must precede visual and responsive validation.
- `app/index.html`, `app/styles.css`, and `app/project-data.json` must be complete before end-to-end launch validation.
- Launch configuration validation must follow creation of the app entry file.

## File Ownership

| File | Primary owner | Responsibility |
| --- | --- | --- |
| `app/index.html` | Coder | Semantic structure, title, styles/data references, project-card rendering |
| `app/styles.css` | Designer-led; Coder implements | Dashboard and card styling, visual hierarchy, responsive behavior, accessibility states |
| `app/project-data.json` | Coder | Top-level `projects` array and project records |
| `.vscode/launch.json` | Coder | Strict launch configuration for the static app |
| `docs/project-pulse-plan.md` | Planner | Implementation phases, assignments, dependencies, and validation |

No role should overwrite another role's assigned file without Orchestrator coordination.

## Validation Expectations

### Functional validation

- `app/index.html` exists and contains the exact title “Project Pulse”.
- `app/index.html` loads `styles.css` and `project-data.json`.
- Every record renders as a `.project-card`.
- Cards show `name`, `owner`, `status`, `recentActivity`, and `priority`.
- Status and priority values remain readable from their text content.
- Missing or malformed project data produces a clear error rather than silently blank output.
- Launching **Run Project Pulse Dashboard** serves the app on port 5500.
- The browser opens `/index.html` and not the app directory listing.

### Responsive and visual validation

- Dashboard renders correctly at mobile, tablet, and desktop widths.
- Project cards adapt through wrapping or columns without overlap.
- Typography remains legible and card spacing is consistent.
- `.dashboard` and `.project-card` selectors apply visibly.
- Cards use rounded corners and shadows.
- Status and priority treatments remain visually distinct.
- No critical content is cut off or requires horizontal page scrolling.

### Accessibility validation

- Heading hierarchy is logical.
- Project data uses semantic elements or clearly associated labels.
- Color is not the only way status or priority is communicated.
- Text and status badges meet practical contrast expectations.
- Interactive elements, if added, have visible keyboard focus.
- Motion respects reduced-motion preferences.
- Data loading and error states have meaningful text.

### Data integrity validation

- `app/project-data.json` parses successfully as JSON.
- The top-level key is `"projects"` and its value is an array.
- Every project includes all required fields:
  - `name`
  - `owner`
  - `status`
  - `recentActivity`
  - `priority`
- Values use stable, predictable types and avoid duplicate or malformed fields.
- Browser-rendered card values match the source JSON.

### Launch configuration validation

- `.vscode/launch.json` parses as strict JSON.
- Configuration is named **Run Project Pulse Dashboard**.
- The working directory is `${workspaceFolder}/app`.
- The command serves on port 5500.
- `serverReadyAction` opens `http://localhost:%s/index.html`.
- The launch configuration opens the dashboard rather than a directory listing.
- Preview server stops cleanly after testing.

## Validation Commands

Where available in VS Code or the Codespace, use:

```bash
python3 -m json.tool app/project-data.json
python3 -m json.tool .vscode/launch.json
python3 -m http.server 5500 --directory app
```

Then open:

```text
http://localhost:5500/index.html
```

If browser tooling is unavailable, validate HTML/CSS references and JSON structure statically, then record the launch-preview limitation.

## Completion Criteria

The implementation is complete when:

- All four assigned files exist.
- The dashboard renders polished project cards.
- Project data is valid and complete.
- Responsive and accessible behavior is verified.
- The VS Code launch configuration opens the dashboard frontend.
- The Orchestrator reports validation results and any remaining risks.

## Open Risks

- Browser loading of JSON may fail if opened directly through a `file://` URL; launch through the local HTTP server avoids this.
- Status and priority categories should be finalized before styling variants are created.
- Very small screens may require further card-density testing.
- Automated browser and accessibility tooling may not be available, so some checks may require manual review.

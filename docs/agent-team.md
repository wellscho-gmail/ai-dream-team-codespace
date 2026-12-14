# Agent team

I will use GitHub Copilot CLI in this Codespace to orchestrate a team of custom agents for Mona's Project Pulse dashboard.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the Planner, Designer, and Coder, separates work into phases, prevents overlapping file changes, and verifies and reports the integrated result. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies edge cases and dependencies, and produces an ordered implementation plan with file assignments and validation expectations. | `.github/agents/planner.agent.md` |
| Designer | Gemini 3.7 Flash (copilot) | Defines the dashboard UX, accessibility, information hierarchy, interaction flow, responsive behavior, and polished visual styling for Project Pulse. | `.github/agents/designer.agent.md` |
| Coder | GPT-5.5 (copilot) | Implements the Project Pulse HTML, CSS, and data behavior within assigned file scopes and creates runnable support such as the `.vscode/launch.json` configuration when needed. | `.github/agents/coder.agent.md` |

## How the team builds Project Pulse

The Orchestrator starts by assigning the Planner to research the repository and create a practical implementation plan. The Orchestrator then delegates design and implementation work in explicit file scopes, running independent work in parallel and dependent work sequentially. The Designer focuses on a polished, accessible dashboard with clear project cards and status treatment, while the Coder builds the runnable frontend and launch configuration. The Orchestrator integrates the result, checks that the app and launch experience hang together, and reports validation and final handoff details.

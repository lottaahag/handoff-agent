# Agent team

I will use GitHub Copilot CLI in a Codespace to orchestrate a four-agent team building Mona's Project Pulse dashboard. The target models below are configured in each agent's definition.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the specialists without implementing code itself. Turns the Planner's plan into phases with explicit file ownership and dependencies, parallelizes independent work, and verifies the integrated result. | [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md) |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository, documentation, dependencies, and edge cases. Produces an implementation plan with file assignments, sequencing, risks, and validation expectations; does not write code. | [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md) |
| Coder | GPT-5.5 (copilot) | Implements dashboard code and logic within assigned files, makes errors explicit, and validates behavior. When assigned, adds runnable-app support such as `.vscode/launch.json`, using the `app` directory and opening `index.html`. | [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md) |
| Designer | Gemini 3.7 Flash (copilot) | Creates the dashboard's UI/UX and styling, emphasizing accessibility, responsive layout, visual hierarchy, project cards, status badges, and clear priorities. Reports design decisions and validation recommendations. | [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md) |

The Orchestrator starts with the Planner, then assigns scoped work to the Coder and Designer. Tasks run in parallel only when their file scopes do not overlap and they have no data dependencies; dependent or overlapping work runs sequentially. All agents leave staging, committing, and pushing to the learner through explicit Copilot CLI prompts.

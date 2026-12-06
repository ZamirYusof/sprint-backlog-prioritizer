# Sprint Backlog Prioritizer

`/sprintb` is a GitHub Copilot skill that recommends a priority order for an Azure DevOps sprint. It ranks each main work item once and lists its open sprint subtasks in the adjacent **Subtasks** column. Apply the recommended order manually in Azure DevOps.

## Use it

1. Open this repository in the GitHub Copilot app or start Copilot CLI from a checkout of this repository. The skill lives at [`.github/skills/sprintb/SKILL.md`](.github/skills/sprintb/SKILL.md).
2. Connect Azure DevOps MCP and sign in with an account that can read the target sprint and its linked work items. If you already have Azure DevOps MCP configured in Copilot, reuse that connection.
3. Enter `/sprintb <Azure DevOps sprint or sprint backlog URL>`. If the app does not show the slash shortcut, enter `Use the sprintb skill to prioritize this sprint: <URL>`. In an existing CLI session, use `/skills reload` if Copilot has not discovered the skill yet.

## Priority order

| Order | Work | Sort rule |
| --- | --- | --- |
| 1 | Main work items with confirmed carry-forward | Customer bugs first. Within each bug group, lowest combined Remaining Work on qualifying carried subtasks first. |
| 2 | New customer bugs in `In Sprint` | Highest effort points first. |
| 3 | Product Backlog Items | Existing backlog order. |
| 4 | Bugs in `New` with an open Intake task | Least remaining work first where estimates are comparable. |
| 5 | Other actionable items | Existing backlog order, with the reason flagged for review. |
| 6 | Explicit non-coding work | Existing backlog order. |

Carry-forward requires an iteration move from the previous sprint and a parent still assigned to that sprint. The main work item gets one rank even when several subtasks carry forward and the parent is still in the previous sprint. The Intake rule takes precedence over the non-coding rule for a qualifying New bug. Copilot flags missing fields that could change the order.

## Example output

| Rank | Main work item | Subtasks | Type / origin | State | Why it ranks here | Estimate |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | #101 — Fix duplicate invoice totals | #201 — Testing (carried, To Do, 2h), #202 — Merge (carried, To Do, 0.5h) | Customer-reported bug | In Sprint | Confirmed carry-forward from the previous sprint | 2.5h carried |
| 2 | #102 — Add invoice search | #203 — Testing (To Do, 3h) | PBI | In Sprint | Existing PBI backlog order | — |

See [GitHub Copilot app setup](https://docs.github.com/en/copilot/how-tos/github-copilot-app/customize-github-copilot-app) and the [Azure DevOps MCP server](https://github.com/microsoft/azure-devops-mcp).

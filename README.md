# ADO Sprint Backlog Ranker

`/sprank` is a GitHub Copilot skill that recommends a priority order for an Azure DevOps sprint. It ranks each main work item once and lists its open sprint subtasks in the adjacent **Subtask** column, with each task's remaining work in **Remaining Hour**. Any open subtask in the target sprint qualifies, including when its parent remains in an older sprint or the product backlog. Compare **Current Rank** with **Suggested Rank** to apply the recommended order manually in Azure DevOps. Current Rank follows the team's **Boards > Sprints > Backlog** order, including groups shown through their sprint subtasks. When the actual position is unavailable, the skill explains what evidence is missing.

## Use it

1. Open this repository in the GitHub Copilot app or start Copilot CLI from a checkout of this repository. The skill lives at [`.github/skills/sprank/SKILL.md`](.github/skills/sprank/SKILL.md).
2. Connect Azure DevOps MCP and sign in with an account that can read the target sprint and its linked work items. If you already have Azure DevOps MCP configured in Copilot, reuse that connection.
3. Enter `/sprank <Azure DevOps sprint or sprint backlog URL>`. If the app does not show the slash shortcut, enter `Use the sprank skill to prioritize this sprint: <URL>`. In an existing CLI session, use `/skills reload` if Copilot has not discovered the skill yet.

Add a priority instruction to the same message when you need to override the default order. For example, enter `/sprank <Azure DevOps sprint URL> Keep #101 as highest priority`. You can use a work-item ID or link. A subtask ID moves its parent row to the requested position.

## Priority order

| Order | Work | Sort rule |
| --- | --- | --- |
| 1 | Confirmed carry-forward and work with a parent still in an older team sprint | Customer bugs first. Within each type and origin group, the smallest confirmed carry-forward with a comparable estimate stays first. Remaining items sort by comparable Remaining Work, with unknown estimates last. |
| 2 | New customer bugs in `In Sprint` | Highest effort points first. |
| 3 | Product Backlog Items | Existing backlog order. |
| 4 | Bugs in `New` with an open Intake task | Least remaining work first where estimates are comparable. |
| 5 | Other actionable items | Existing backlog order, with the reason flagged for review. |
| 6 | Explicit non-coding work | Existing backlog order. |

Confirmed carry-forward requires a verified move from the immediately preceding sprint and a parent still assigned to that sprint. Parents from older team sprints also qualify for the top tier when they have actionable sprint subtasks. Their totals use those open subtasks. Product backlog parents follow the regular tiers based on their type, state, and linked tasks. A parent gets one row even when several of its subtasks are in the target sprint. The Intake rule takes precedence over the non-coding rule for a qualifying New bug. Copilot flags missing fields that could change the order.

## Example output

| Current Rank | Suggested Rank | Main work item | Subtask | Remaining Hour | Type/Origin | State | Reasoning |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2 | 1 | #101 — Fix duplicate invoice totals | #201 — Testing (To Do, carried)<br>#202 — Merge (To Do, carried) | 2<br>0.5 | Customer-reported bug | In Sprint | Confirmed carry-forward from the previous sprint. |
| 1 | 2 | #102 — Add invoice search | #203 — Testing (To Do) | 3 | PBI | Approved | Product backlog parent. The sprint backlog shows its group through the open Testing task. |


See [GitHub Copilot app setup](https://docs.github.com/en/copilot/how-tos/github-copilot-app/customize-github-copilot-app) and the [Azure DevOps MCP server](https://github.com/microsoft/azure-devops-mcp).

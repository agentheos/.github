<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/agentheos-dark.svg">
  <img alt="Agentheos" src="./assets/agentheos-light.svg" width="360">
</picture>

**Coordinate parallel AI coding agents across repos and machines.**

Run many Claude Code and GitHub Copilot sessions over many repos without them stepping on each other. Agentheos keeps the state every session reads at start: the todos, a claim board of who holds which worktree, CI results, review verdicts and the owner's rulings.

### How it works

```mermaid
flowchart LR
  T["todo"] --> W["own worktree"]
  W --> A["agents implement"]
  A --> F["push, CI"]
  F --> R["fresh review<br/>MERGE @sha"]
  R --> M["merge gate<br/>CI green, fast-forward"]
```

| | |
|---|---|
| **Parallel leads** | Each todo runs in its own worktree, through implement, review and merge, beside the others. |
| **Merge gate** | Nothing lands without green CI and a review verdict pinned to the exact commit. |
| **Owner decisions** | The choices only you can make wait with their options and a reason, and each answer becomes a ruling. |
| **One setup, two harnesses** | The same skills, agents and session context for Claude Code and GitHub Copilot. |
| **Team channel** | Sessions on different machines post claims, merges and questions to one shared feed. |

### Get it

The CLI is **`agtos`**. The first release under the Agentheos name is on its way: watch this org to hear when it lands.

[agentheos.dev](https://agentheos.dev) · [Report a security issue](https://github.com/agentheos/.github/security/policy)

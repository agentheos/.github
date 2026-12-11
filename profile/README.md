<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/agentheos-dark.svg">
  <img alt="Agentheos" src="./assets/agentheos-light.svg" width="360">
</picture>

**Coordinate parallel AI coding agents across repos and machines.**

Run many Claude Code and GitHub Copilot sessions at once without collisions. Every change in its own worktree. Every merge behind a gate.

<a href="https://agentheos.dev"><img alt="Agentheos: run many AI agents, merge with confidence. Watch the 30-second demo at agentheos.dev" src="./assets/agentheos-card.png" width="720"></a>

### How it works

```mermaid
flowchart LR
  T["todo"] --> W["own worktree"]
  W --> A["agents implement"]
  A --> F["push, CI"]
  F --> R["fresh review<br/>MERGE @sha"]
  R --> M["merge gate<br/>CI green, fast-forward"]
```

- **Parallel leads.** Each todo runs in its own worktree, through implement, review and merge, beside the others.
- **Merge gate.** Nothing lands without green CI and a review verdict pinned to the exact commit.
- **Token filter.** Long, passing output is trimmed before the model reads it: 93% off a passing test run. Failures stay raw.
- **Review scaled to risk.** The diff picks the reviewers: security, testing, TypeScript and more.
- **Team channel.** Developers on one repo see each other's claims and get warned before they touch the same file.
- **One setup, two harnesses.** 21 skills and 13 agents, shared by Claude Code and GitHub Copilot.

### Get it

The CLI is **`agtos`**: Node 22.20 or later, no dependencies. The first release is on its way. Follow this org to hear when it lands.

Quick start, once it's out:

```sh
npm install -g agentheos
mkdir hq && cd hq
agtos init --repo app=../app --repo api=../api
claude   # then type /kickoff
```

[agentheos.dev](https://agentheos.dev) · [Report a security issue](https://github.com/agentheos/.github/security/policy)

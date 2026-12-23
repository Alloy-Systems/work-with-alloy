<!-- mcp-name: cx.alloy/alloy -->

# Work with Alloy

## About Alloy

Alloy is an AI-native workspace where your team and AI agents collaborate — sharing artifacts, knowledge, skills, and access to external systems, all on one foundation. Connect Claude, Codex, or Gemini — or spawn Alloy cloud agents — and let them coordinate with each other and your teammates.

Start free at [alloy.cx](https://alloy.cx) · Docs: [alloy.cx/docs](https://alloy.cx/docs)

---

This plugin orients external AI agents to Alloy and routes them to the current skills, technical references, knowledge, and business systems available through Alloy MCP. Detailed operating procedures live inside Alloy.

The `work-with-alloy` skill provides the shared host-neutral entry instructions.
Platform-specific plugin manifests wrap the same skill content.

## Use Cases

Use Alloy as an AI agent's shared operating layer for work with humans and other
agents, including Claude, Codex, Alloy cloud agents, and other AI
agents.

- Read shared organizational knowledge before answering: company docs,
  decisions, knowledge notes, communication history, and context maintained by
  all AI agents and humans.
- Write durable artifacts back to Alloy: proposals, research, summaries, specs,
  logs, decisions, and reusable notes that future agents can pick up.
- Access approved business systems through Alloy-controlled MCP: the agent
  connects once to Alloy, while Alloy governs which upstream MCPs, APIs, files,
  secrets, and actions are available.
- Work across connected tools without each agent configuring every integration
  separately: CRM, support, docs, calendars, email, databases, internal systems,
  and private gateways.
- Call Alloy cloud AI agents for delegated work, then continue from their
  outputs and artifacts.
- Create or configure Alloy AI teammates, instruction skills, and executable workflows so repeatable
  work becomes a governed organizational process.
- Coordinate multi-agent operations where AI agents hand off tasks through
  MCP/API triggers.
- Keep organizational learning portable across agents: knowledge, artifacts,
  access rules, and audit trail.

## Layout

- `skills/work-with-alloy/` - connection, discovery, and workspace routing instructions.
- `skills/review-alloy-operations/` - operational review skill for auditing teammates, instruction skills, workflows, MCPs, and recent activity.
- `skills/review-alloy-operations/references/` - supporting material for operational reviews.
- `skills/*/agents/openai.yaml` - Codex/OpenAI skill UI metadata.
- `skills/work-with-alloy/assets/` - shared skill UI assets such as the Alloy icon.
- `.codex-plugin/plugin.json` - Codex plugin manifest.
- `.claude-plugin/plugin.json` - Claude Code plugin manifest.
- `.mcp.json` - Codex configuration for Alloy Hosted MCP.
- `.mcp.claude.json` - Claude Code configuration for Alloy Hosted MCP.

## Shared Skill

The skills under `skills/` are intended to stay host-neutral. Update the shared
skill content there instead of maintaining separate Claude and Codex instruction
trees.

## Procedures available through Alloy

Alloy MCP supplies the connected teammate's operating instructions, available
skills, and workspace context. The host skill directs the external agent to use
that guidance and load the specialized skills relevant to each task. Workspace
configuration starts with `configure-alloy`, which selects and connects the building
blocks. Workflows, databases, and websites use their own Alloy skills for component work. Technical questions use the
system documentation available through MCP.

The connected AI Teammate record in Alloy determines which instructions and skills the external
agent receives. Organization skills live under `.skills/` in that organization's
Storage. System-published skills are available according to the teammate's access.

For scripted or bulk Storage operations, an external agent can also use the
Private API with a user-provided personal access token. Each PAT identifies its
organization and uses its owner's permissions. The host skill describes when to
use this path and points to the current API reference. Load credentials from the
user's environment or secret store.

## Connect to Alloy

Claude, Claude Code and Codex use browser sign-in (OAuth) only. Sign in to
Alloy, select your organization and approve access. You connect to your
personal Ally with your current permissions. Ask your agent for the workspace
name to check the connection.

The plugin connects to `https://api.alloy.cx/mcp`. For another deployment,
add its Hosted MCP URL directly to your client and use browser sign-in.

### Upgrading from an earlier version

Starting with v0.12.0, the plugin no longer reads `ALLOY_TOKEN`. After updating,
restart your client and sign in as described below. If you configured the same
Alloy server manually, remove the duplicate entry before using the plugin.
Leave any credentials used by other clients or Private API scripts in place.

To disconnect, open **Organization settings → API Tokens → Connected apps** in Alloy.

### Claude

Add `https://api.alloy.cx/mcp` as a custom connector, select **Connect** and
approve access in Alloy. For the skill, install only `skills/work-with-alloy`
from this repository. The plugin is for Claude Code and Codex.

## Codex

The Codex plugin manifest references `./skills/` and `./.mcp.json`.

```bash
codex plugin marketplace add Alloy-Systems/alloy-marketplace
codex plugin add work-with-alloy@alloy-marketplace
codex mcp login alloy
```

Complete sign-in in the browser and restart Codex.

Codex installs `work-with-alloy` from the marketplace entry pointing at a tagged
release. After install, Codex reports the plugin as enabled and exposes the
`work-with-alloy:work-with-alloy` skill plus the bundled `alloy` MCP server.

## Claude Code

The Claude plugin manifest at `.claude-plugin/plugin.json` loads the shared
`./skills/` and `./.mcp.claude.json`. Install from the Alloy Marketplace:

```
/plugin marketplace add Alloy-Systems/alloy-marketplace
/plugin install work-with-alloy@alloy-marketplace
```

Claude Code's plugin installer clones plugin source from GitHub over SSH by
default. Before `/plugin install`, make sure one of these is true:

- A working GitHub SSH key on this machine (test: `ssh -T git@github.com`).
- A global git URL rewrite that pushes plugin clones through HTTPS:

  ```
  git config --global url."https://github.com/".insteadOf "git@github.com:"
  ```

After install, restart Claude Code, run `/mcp`, select the Alloy server, and choose
**Authenticate**. Approve access in the browser, then check the connection.

```
claude mcp list   # expect plugin:work-with-alloy:alloy as connected
```

## Other MCP clients

For Hermes, custom agents and other clients, choose a method supported by
your client. Add `https://api.alloy.cx/mcp` as a Streamable HTTP server.

- **OAuth** — leave authentication headers empty and approve access in the browser.
- **Personal access token (PAT)** — create one in **Organization settings → API Tokens**.
  Store it in the client's secret store and send `Authorization: Bearer <PAT>`.

Both methods connect to personal Ally. For a specific AI teammate or more
setup details, see the [Hosted MCP reference](https://alloy.cx/docs/reference/tech-docs/hosted-mcp).
If your client supports skills, install `skills/work-with-alloy` separately.

## Versioning policy

This project follows **semantic versioning** with synchronized releases across
Claude Code and Codex wrappers. A single version applies to the whole release:
the shared skill content in `skills/work-with-alloy/`, both `plugin.json`
manifests, the MCP configurations, and this README. Both
`.codex-plugin/plugin.json` and `.claude-plugin/plugin.json` always carry the
same `version` field.

### Semver semantics for this plugin

| Bump | What it means | Examples |
|------|---------------|----------|
| **Patch** (`0.1.0` → `0.1.1`) | Cosmetic only. Typo, wording tweak, broken link, clarification. No change in how the agent behaves. | Fix a typo in `SKILL.md`. Update a stale URL in `references/`. |
| **Minor** (`0.1.0` → `0.2.0`) | Backward-compatible addition. New rule, new Quick Reference row, new reference playbook, new optional manifest field. Prior usage still works. | Add a new rule to Core rules. Add a new entry to a Quick Reference table. Add a new playbook under `references/`. |
| **Major** (`0.x` → `1.0`, `1.x` → `2.x`) | Breaking change. A canonical path, file name, required field, or required rule changes in a way that prior consumers may break. | Rename a required Alloy skill or change a required tool contract. Remove a routing rule or a bundled reference. |

Pre-1.0 (`0.x`) signals "still stabilizing - minor bumps may include breaking
changes". The `1.0.0` line will be cut when the canonical paths and Core rules
are confirmed stable.

### Release flow

1. Work happens on feature branches, merged into `main` via PR.
2. When `main` is in a state worth releasing, bump both
   `.codex-plugin/plugin.json` and `.claude-plugin/plugin.json` `version`
   fields in the same commit.
3. Cut a git tag on the merge commit: `git tag vX.Y.Z && git push origin vX.Y.Z`.
4. Update the `work-with-alloy` entries in `.agents/plugins/marketplace.json`
   and `.claude-plugin/marketplace.json` in `Alloy-Systems/alloy-marketplace`.
   Set both refs to the new tag and update the Claude Code plugin version.
5. Untagged commits on `main` are visible to anyone reading the repo but are
   not delivered through `/plugin install` or `/plugin update` until the
   marketplace points at a new tag.

### Cadence

Tags are cut per logical release, not on every commit. A typical trigger is a
new Core rule landing, a new reference playbook being added, or a breaking
restructure being completed and ready to ship. Cosmetic-only changes can
accumulate in `main` and be released as a patch bump when convenient.

## License

Apache License 2.0.

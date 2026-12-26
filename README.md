# my-openchamber

Portable copy of my OpenChamber + OpenCode setup — UI settings, MCP servers, skills and extensions — so a new machine gets the same working environment with one command.

## What travels

| Path in repo | Comes from | Notes |
|---|---|---|
| `config/openchamber/settings.json` | `~/.config/openchamber/settings.json` | machine-local keys stripped (see below) |
| `config/openchamber/preferences.json` | `~/.config/openchamber/preferences.json` | UI preferences |
| `config/openchamber/plugin-switches.json` | `~/.config/openchamber/plugin-switches.json` | enabled/disabled plugins |
| `config/opencode/opencode.json` | `~/.config/opencode/opencode.json` | MCP servers, plugins, compaction, websearch, providers (direct Vibe proxy) |
| `config/cortexkit/magic-context.jsonc` | `~/.config/cortexkit/magic-context.jsonc` | Magic Context historian/dreamer models |
| `config/opencode/AGENTS.md` | `~/.config/opencode/AGENTS.md` | global agent instructions |
| `config/agents/README.md` | `~/Documents/Agents/README.md` | agent workspace README |
| `manifests/skills.json` | `~/.agents/skills` | 182 skills pinned to 5 packs by commit (44 upstream, 135 OMP, 3 dsh) |
| `manifests/extensions.json` | `~/.config/openchamber/extensions.json` | extension repos pinned by commit, plus capability grants |

Skills and extensions are **pinned, not vendored**: the repo stores repo URL + commit, and `apply` clones exactly that. Small repo, reproducible result. The skill packs are `anthropics/skills`, `cursor/plugins`, `mattpocock/skills`, `aaxyat/aaxyat-OMP-Config`, and `aaxyat/my-dsh`; the fourth carries the skills installed through OMP, the last the three dsh harness skills. Extension pins cover both store-installed extensions and the local-folder `aaxyat/*` extensions, whose repo URL is read from their git `origin`.

## What never travels

`capture` copies an explicit allowlist, so these stay on the machine that owns them:

- `relay-identity.json` — private signing key
- `remote-clients.json`, `client-pairing-sessions.json` — pairing tokens
- `git-credential-endpoint.json` — per-install secret
- `~/.config/opencode/service.json` — OpenCode server password
- `~/.dsh/.credentials.yaml` — provider credentials
- `~/.config/opencode/stitch-api-key` — Stitch MCP key; `opencode.json` reaches it as `{file:~/.config/opencode/stitch-api-key}` so the secret never enters this repo
- `chats/`, `memory.json` (unless `--memory`), `message-search.sqlite*` — session data
- `settings.json` keys: `projects`, `activeProjectId`, `lastDirectory`, `homeDirectory`, `desktopLocalPort`, `desktopWindowState`, `desktopHosts`, `securityScopedBookmarks`, `permissionAutoAccept`, `ghCliActive`, `sttLocalModel`

Provider auth is per machine on purpose: run `opencode auth login` (or import) after `apply`.

## New machine

```bash
git clone https://github.com/aaxyat/my-openchamber.git ~/Documents/Projects/my-openchamber
cd ~/Documents/Projects/my-openchamber
./bin/oc-sync apply --dry-run     # see exactly what would change
./bin/oc-sync apply
```

Then quit and reopen OpenChamber, and authenticate providers. Sign in to Cloudflare MCP once from the MCP list; it uses OpenCode's native remote OAuth and stores its tokens per machine in OpenCode's credential store.

`apply` backs up every file it overwrites as `<name>.bak-<timestamp>` next to the original, so a bad run is one `mv` away from undone. On a machine that already has OpenChamber settings, `apply` merges: portable keys are overwritten, machine-local ones (`projects`, `lastDirectory`, window state, ports) are kept. `opencode.json` is merged too: repo providers/MCP servers win for the same name so fixes propagate, while machine-only providers, MCP servers, and an MCP server's local `disabled` flag are preserved.

## After changing settings on a machine

```bash
./bin/oc-sync capture     # this machine -> repo
git diff                  # check what moved
git commit -am "settings: ..."
git push
```

`./bin/oc-sync status` shows drift between the repo and the current machine (files, skill links, pack commits) without writing anything.

### Updating a skill pin

The pack clones under `${SKILL_PACKS_DIR}` are what `capture` reads. To take a newer revision of a pack — for example after the OMP repo syncs new skills — advance its clone, then capture:

```bash
git -C ~/.local/share/agent-tools/skill-packs/omp fetch origin main
git -C ~/.local/share/agent-tools/skill-packs/omp checkout FETCH_HEAD
./bin/oc-sync capture
```

`capture` writes the new HEAD into `manifests/skills.json`; commit that with the rest. Other machines get it on their next `apply`, which checks out exactly the pinned commit.

## Prerequisites on a target machine

- `git`, `python3`
- `node` — resolved as `$NODE`, then `PATH`, then `~/.dsh/.../node/bin/node`, then `~/.local/bin/node`
- MCP dependencies under `${AGENT_TOOLS}`:
  - `playwright-mcp/` — `@playwright/mcp` + browsers
- Cloudflare MCP is a native remote server (`https://mcp.cloudflare.com/mcp`); authorize it once per machine from OpenChamber/OpenCode's MCP sign-in. No `mcp-remote` bridge or `~/.mcp-auth` copy is needed.
- Stitch MCP key at `~/.config/opencode/stitch-api-key`, mode `600`, no trailing newline (create it at stitch.withgoogle.com → Stitch settings → API Keys). Without it `stitch` still reports connected — `/mcp` initialize needs no auth — but every tool call fails with "missing required authentication credential"
- Mistral key at `~/.config/opencode/mistral-api-key`, no trailing newline — the same key vibe-proxy holds on adguard (`~/.config/vibe-proxy/key`). `opencode.json` reads it through `{file:...}` for the `vibe` provider, which talks to vibe-proxy over the tailnet at `http://100.123.112.11:8788/openai/v1`. It is registered but not the default: work runs on `opencode-go/deepseek-v4.1-flash`, since Mistral-backed models cost more.

## Environment overrides

| Variable | Default | Purpose |
|---|---|---|
| `OPENCHAMBER_CONFIG_DIR` | `~/.config/openchamber` | OpenChamber config root |
| `OPENCODE_CONFIG_DIR` | `~/.config/opencode` | OpenCode config root |
| `CORTEXKIT_CONFIG_DIR` | `~/.config/cortexkit` | Magic Context config root |
| `SKILLS_LINK_DIR` | `~/.agents/skills` | where skill symlinks are created |
| `SKILL_PACKS_DIR` | `${AGENT_TOOLS}/skill-packs` | where skill packs are cloned |
| `AGENT_TOOLS` | `/opt/agents/tools` if present, else `~/.local/share/agent-tools` | MCP dependency root |
| `AGENTS_WORKSPACE` | `~/Documents/Agents` | durable agent workspace; `apply` creates its six directories (`bin`, `data`, `logs`, `state`, `tmp`, `tools`) |
| `NODE` | auto-detected | node binary for the local MCP servers |

## Notes

- Quit OpenChamber before `apply` — a running instance rewrites `settings.json` on exit.
- Extensions are cloned at pinned commits. If one needs a build step, run `bun install && bun run build` in its directory afterwards. Token Meter 1.9.0 and Resource Monitor 1.6.0 ship their built files, so neither needs it; both extensions' `service` grants are recorded in the manifest, so they start without a permission prompt.
- Reopen an extension panel after an update: OpenChamber does not reload an open panel's iframe when the extension underneath changes.
- `~/.config/opencode/AGENTS.md` is captured here as a regular file. If a machine has it symlinked elsewhere, `apply` replaces the link with the repo's content instead of writing through it.
- The durable agent workspace is `~/Documents/Agents`; `apply` creates its `bin`, `data`, `logs`, `state`, `tmp`, `tools` directories (mode `700`) and writes its README. `./bin/oc-sync status` exits non-zero when anything drifts, including pinned extension commits.
- `apply --memory` is not a flag; capture memory with `./bin/oc-sync capture --memory` when you want agent memory to travel too.

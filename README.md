# CloudBake for Claude Code, Codex and Grok

Render Blender scenes on cloud GPUs without leaving your coding agent. Ask for frames of a .blend in your project:
the file goes to [CloudBake](https://cloudbake.ai), a cloud GPU renders it, and the frames are saved back into
your project. It also makes an MP4 of a render and converts scenes to .glb, .fbx and .usdz; in Claude Code and
Codex, it makes 3D Gaussian splats too.

```
> Render frames 1 to 24 of kitchen.blend and put them in renders/

⏺ cloudbake - upload (name: "kitchen.blend")
⏺ cloudbake - render (upload: "up_…", frames: "1-24")
⏺ cloudbake - status (job: "rq_…", wait: true)
⏺ cloudbake - download (job: "rq_…", folder: "renders")
```

This repository holds a plugin for three coding agents:

- **Claude Code**: `claude-code/`. CloudBake's hosted server, signed in with your CloudBake account (no key), and a
  skill that tells Claude how to render well.
- **Codex** (OpenAI): `codex/`, the same server and skill for Codex. See [Codex](#codex).
- **Grok Build** (xAI's coding agent): the repository's root, a small local server that uses an API key. See
  [Grok Build](#grok-build).

Grok through the xAI API is at [Grok through the xAI API](#grok-through-the-xai-api). ChatGPT and claude.ai
connect to CloudBake without a plugin: see [Connect AI](https://cloudbake.ai/docs/connect).

You need a CloudBake account. CloudBake is invite-only for now: [request access](https://cloudbake.ai). Every
account starts with $5 of credit.

## Claude Code

In Claude Code, type these two commands:

```
/plugin marketplace add Darkmatter-AI/cloudbake-claude-plugin
```

```
/plugin install cloudbake@cloudbake
```

Then `/reload-plugins`, type `/mcp`, pick **cloudbake** and sign in: the browser opens CloudBake, you click
**Allow**. To check it works, ask: **"Which CloudBake account am I using?"**

Ask in your own words:

- "Render frame 1 of kitchen.blend with CloudBake."
- "Render frames 1-120 of cave_walk.blend at 1920x1080, 128 samples, into renders/cave."
- "Make an MP4 of that render, leaving out frames 25-30."
- "Make a splat of the statue in museum.blend."
- "Convert kitchen.blend to .glb and .usdz."

Claude checks the scene, renders one test frame first and shows it to you, then asks before the rest. It sends
files and saves frames with `curl` lines the server gives it. More in [claude-code/README.md](claude-code/README.md).

**Upgrading from 0.4 or earlier**, which ran a local server with an API key: update (below), then `/mcp` to sign
in. The key is no longer used; revoke it in [Connections](https://cloudbake.ai/app/connections). Already added
CloudBake with `claude mcp add … https://cloudbake.ai/mcp`? Claude Code uses that one and skips the plugin's copy
of the same server; the plugin still adds the skill.

- Update: `/plugin marketplace update cloudbake`, then `/plugin update cloudbake@cloudbake` and `/reload-plugins`.
- Remove: `/plugin uninstall cloudbake@cloudbake`, and `/plugin marketplace remove cloudbake`.

### Before you send a scene

- Save it with **Blender 5.2 or older.** CloudBake runs Blender 5.2.
- Give it a **camera**, set as the scene's camera.
- **Pack its textures** into the file: File › External Data › Pack Resources, then save.
- A file can be 4 GiB at most, and a job 2,000 frames.

The job checks the scene on a CPU before any GPU starts. A scene that cannot render stops there, with a
sentence that says what to change, and costs nothing.

### What it costs

GPU time is paid from your CloudBake credit. A small test frame costs about a cent; big frames with many
samples cost more, and a splat about $1.75. A convert and an MP4 are free. When a job ends, `status` says what it
cost, so after a test frame Claude can say what the whole job would cost.

An account runs 3 jobs at once, and a job beyond that is refused, not queued. Claude puts the frames of an
animation in one job (up to 2,000 frames) rather than starting many.

## Codex

CloudBake's plugin for Codex adds CloudBake's hosted server (`https://cloudbake.ai/mcp`) and a skill that tells
Codex how to render: check the scene, send it, render one test frame, show it, then the rest, and save the
frames and an MP4 into the project. You sign in with your CloudBake account in the browser; there is no key.

In a terminal:

```bash
codex plugin marketplace add Darkmatter-AI/cloudbake-claude-plugin
```

```bash
codex plugin add cloudbake@cloudbake
```

```bash
codex mcp login cloudbake
```

The last one opens CloudBake in your browser: sign in, check that it names Codex, and click **Allow**. In the Codex
app, the plugin is also under **Plugins**, once the first command has added the marketplace.

Then start Codex in a folder with a .blend and ask: **"Render frame 1 of scene.blend with CloudBake."** Codex sends
the file and saves the frames with `curl`, in the project folder. Those `curl` lines need the network: if your Codex
sandbox has none, Codex asks before running them.

- Update: `codex plugin marketplace upgrade cloudbake`.
- Remove: `codex plugin remove cloudbake@cloudbake`, then `codex plugin marketplace remove cloudbake`.
- Already added CloudBake with `codex mcp add cloudbake --url https://cloudbake.ai/mcp`? That works as it is; the
  plugin adds the skill. Use one or the other: `codex mcp remove cloudbake` takes the first one out.

## Grok Build

[Grok Build](https://docs.x.ai/build/overview), xAI's coding agent, reads Claude Code plugins, so it installs this
one from the repository's root: a small local server, on Node.js 20 or later, which sends the .blend from your
project and saves the frames into it. It has no `splat` yet.

```bash
grok plugin install Darkmatter-AI/cloudbake-claude-plugin
```

Grok cannot ask for a key at install. Make one at [Connections](https://cloudbake.ai/app/connections), click Copy,
and save it where the plugin looks for it (or set `CLOUDBAKE_API_KEY` in the shell that starts Grok):

```bash
mkdir -p ~/.config/cloudbake && pbpaste > ~/.config/cloudbake/api_key && chmod 600 ~/.config/cloudbake/api_key
```

On Linux, run `cat > ~/.config/cloudbake/api_key`, paste, then press Ctrl-D. `grok mcp doctor cloudbake` checks that
the server starts. Then ask Grok: **"Render frame 1 of scene.blend with CloudBake."**

**If Claude Code also has CloudBake as a server** (added with `claude mcp add … cloudbake https://cloudbake.ai/mcp`),
Grok imports that entry from `~/.claude.json`, and it outranks the plugin's server of the same name. The session
then has no CloudBake tools ("auth required"), although `grok mcp doctor` shows the plugin's server as healthy.
Tell Grok not to import Claude Code's MCP servers, in `~/.grok/config.toml`:

```toml
[compat.claude]
mcps = false
```

(or start Grok with `GROK_CLAUDE_MCPS_ENABLED=false`). Claude Code keeps its own server.

Without the plugin, Grok Build can also use the hosted server, with a key:
`grok mcp add --transport http cloudbake https://cloudbake.ai/mcp --header 'Authorization: Bearer ${CLOUDBAKE_API_KEY}'`
(in single quotes: Grok fills in the variable each time it starts, so the key is not written in its config).

## Grok through the xAI API

The xAI API calls remote MCP servers itself ([Remote MCP tools](https://docs.x.ai/developers/tools/remote-mcp)):
you name CloudBake's server in the request, with your CloudBake key, and Grok renders. `grok/render-with-grok.mjs`
does it in one request, with plain Node:

```bash
XAI_API_KEY=xai-… CLOUDBAKE_API_KEY=cb_live_… node grok/render-with-grok.mjs
```

The tool it sends is:

```json
{
  "type": "mcp",
  "server_url": "https://cloudbake.ai/mcp",
  "server_label": "cloudbake",
  "allowed_tools": ["whoami", "render", "status", "download", "video"],
  "authorization": "cb_live_…"
}
```

xAI's servers call CloudBake, so the scene must be online: the sample, an upload made earlier (`upload: "up_…"`),
or a link to a .blend (`url`). The frames come back as links. A sample frame takes about a minute and a cent;
the tokens are paid from your xAI credit. xAI stops a tool call after 60 seconds, and `status` with `wait` can
wait up to 90, so the first wait may come back as a timeout: Grok calls `status` again, and the job is not affected.

## The local server's tools (Grok Build)

| Tool | What it does |
| --- | --- |
| `render` | Uploads a .blend (or reuses an upload, or the hosted sample) and starts a render of the frames you name. |
| `convert` | The same for a convert to .glb, .fbx or .usdz. |
| `status` | How a job is going. With `wait`, it waits until the job ends, up to 5 minutes a call. A job that has ended says what it cost. |
| `download` | Saves what a job made into a folder: one PNG a frame, frames.zip, or the converted files. |
| `cancel` | Stops a job. Frames already made are kept. |
| `whoami` | Which account and key the plugin uses, its balance, the jobs running now, and the limits. |
| `video` | Makes an MP4 of a finished render's frames (all, or `frames` / `leave_out`), free in the beta, and saves it into `renders/<job id>/`. |

The plugin calls the same API as the [quickstart](https://cloudbake.ai/docs/quickstart) and the
[API reference](https://cloudbake.ai/docs/api). Your files go straight to storage, and the frames come straight
back.

## Develop

| Path | What it is |
| --- | --- |
| `claude-code/` | The Claude Code plugin, the one listed in Claude's plugin directory: `.claude-plugin/plugin.json` (its listing and icon), `.mcp.json` (the hosted server, with OAuth), `skills/render/SKILL.md`, its README and LICENSE. |
| `.claude-plugin/marketplace.json` | The marketplace this repository is, listing the Claude Code plugin in `claude-code/`. |
| `.claude-plugin/plugin.json` | The root plugin, with the local server and the API key it asks for (`userConfig.api_key`, sensitive). Grok Build installs it; Claude Code no longer does. |
| `.agents/plugins/marketplace.json` | The marketplace Codex reads, listing the Codex plugin in `codex/`. |
| `codex/` | The Codex plugin, on its own so Codex installs only it: `.codex-plugin/plugin.json` (its listing), `.mcp.json` (the hosted server, with OAuth), `skills/render/SKILL.md` and `assets/icon.png`. |
| `.grok-plugin/plugin.json` | What Grok Build lists. It uses `.mcp.json` and `skills/` as Claude Code does. |
| `grok/render-with-grok.mjs` | Grok through the xAI API, in one request. |
| `.mcp.json` | Starts the local server with `node`, and passes it the key and the project folder. |
| `server/cloudbake-mcp.mjs` | The local MCP server, for Grok Build: plain Node, no packages, over stdio. Its key comes from the plugin, `CLOUDBAKE_API_KEY`, or `~/.config/cloudbake/api_key`. |
| `skills/render/SKILL.md` | How Grok Build renders with the local server: check the scene, one test frame first, follow, download, an MP4. |
| `test/` | Tests of the server against a fake API (`fake-api.mjs`). |

- **Test:** `node --test test/*.mjs` (Node 22 or later, for the fake API's PNG). Nothing is sent to CloudBake.
- **Check the manifests:** `claude plugin validate ./claude-code --strict`, `claude plugin validate .` and `grok plugin validate .`. Codex has no validator:
  `codex plugin marketplace add /path/to/this/repo`, then `codex plugin add cloudbake@cloudbake`, installs it from here.
  `codex/` holds no server: Codex copies the whole plugin folder, and an agent that finds a server there may run it.
- **Try the Claude Code plugin from here:** `claude --plugin-dir /path/to/this/repo/claude-code` in a folder with a
  .blend, then `/mcp` to sign in. If you also added CloudBake with `claude mcp add`, Claude Code uses that server and
  skips the plugin's (the same address).
- **Try the local server without spending:** `node test/fake-api.mjs --serve` prints the variables to start an agent
  with, then `claude --plugin-dir /path/to/this/repo`.
- **Release a change:** bump `version` in the plugins it touches: `claude-code/.claude-plugin/plugin.json`,
  `codex/.codex-plugin/plugin.json`, or for the local server `.claude-plugin/plugin.json`, `.grok-plugin/plugin.json`
  and `VERSION` in the server, together. People stay on the version they have until it changes.

Questions and problems: [open an issue](https://github.com/Darkmatter-AI/cloudbake-claude-plugin/issues), or
write to hello@cloudbake.ai.

## License

MIT. See [LICENSE](LICENSE).

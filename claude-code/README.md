# CloudBake for Claude Code

Render Blender scenes on cloud GPUs without leaving Claude Code. Ask for frames of a .blend in your project: the
file goes to [CloudBake](https://cloudbake.ai), an NVIDIA GPU renders it with Cycles, and the frames are saved back
into your project. It also makes an MP4 of a render, a 3D Gaussian splat of a scene that you can turn around in a
browser, and converts scenes to .glb, .fbx and .usdz.

```
> Render frames 1 to 24 of kitchen.blend and put them in renders/

⏺ cloudbake - upload (name: "kitchen.blend")
⏺ Bash(curl -fsS -T kitchen.blend …)
⏺ cloudbake - render (upload: "up_…", frames: "1")        one test frame first
⏺ cloudbake - render (upload: "up_…", frames: "1-24")
⏺ cloudbake - status (job: "rq_…", wait: true)
⏺ cloudbake - download (job: "rq_…", folder: "renders")
```

## What you need

- **Claude Code.**
- **A CloudBake account.** CloudBake is invite-only for now: [request access](https://cloudbake.ai). Every account
  starts with $5 of credit. There is no key to make: the plugin signs in with your CloudBake account.

## Install

From Claude's plugin directory: add **CloudBake** on claude.ai (Customize › Plugins), and Claude Code picks it up
the next time it starts.

Or from this repository: `/plugin marketplace add Darkmatter-AI/cloudbake-claude-plugin`, then
`/plugin install cloudbake@cloudbake`.

Then type `/mcp`, pick **cloudbake**, and sign in: the browser opens CloudBake, you click **Allow**, and you are
done. To check, ask **"Which CloudBake account am I using?"**

## Use it

- "Render frame 1 of the CloudBake sample scene and show it to me."
- "Render frames 1-120 of cave_walk.blend at 1920x1080, 128 samples, into renders/cave."
- "Make an MP4 of that render, leaving out frames 25-30."
- "Make a splat of the statue in museum.blend."
- "Convert kitchen.blend to .glb and .usdz."

Claude checks the scene, renders one test frame first and shows it to you, then asks before the rest. Each job is
also on [Requests](https://cloudbake.ai/app/requests), and what it cost on [Credits](https://cloudbake.ai/app/credits).

## Before you send a scene

Save it with Blender 5.2 or older, give it a camera, and pack its textures into the file (File › External Data ›
Pack Resources). A file can be 4 GiB, a job 2,000 frames. The job checks the scene on a CPU before any GPU
starts: a scene that cannot render stops there, with a sentence that says what to change, and costs nothing.

## What it costs

GPU time is paid from your CloudBake credit: a small test frame costs about a cent, a splat about $1.75. An MP4 and
a convert are free. When a job ends, Claude says what it cost.

## What the plugin is

CloudBake's hosted MCP server (`https://cloudbake.ai/mcp`, with OAuth sign-in) and a skill that tells Claude how to
use it well.

**Where your data goes.** The tools talk only to cloudbake.ai. Files do not pass through them: the tools answer one-hour links, and
Claude sends and saves the files itself with `curl` on your computer, with commands written out in the plugin's skill. It
sends only the .blend you name, and saves into `renders/` in your project (or the folder you ask for). They send a .blend to, and fetch frames from,
CloudBake's own storage on Cloudflare R2 (`<account>.r2.cloudflarestorage.com`), through links signed for one file
that last an hour. CloudBake keeps your account (name, email address) and a record of your jobs; uploads and what a
job made are deleted after 14 days. The tools send Claude your email address (from `whoami`) and your jobs' state,
cost and links, nothing else. The [privacy notice](https://cloudbake.ai/privacy) has the whole of it. [Privacy](https://cloudbake.ai/privacy) · [Terms](https://cloudbake.ai/terms) ·
[Support](https://cloudbake.ai/support)

## License

MIT. See [LICENSE](LICENSE).

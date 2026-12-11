# CloudBake for Claude Code

Render Blender scenes on cloud GPUs without leaving Claude Code. Ask for frames of a .blend in your project: the
file goes to CloudBake, an NVIDIA GPU renders it with Cycles, and the frames are saved back into your project. It
also makes an MP4 of a render, a 3D Gaussian splat of a scene that you can turn around in a browser, and converts
scenes to .glb, .fbx and .usdz.

## What you need

- **Claude Code.**
- **A CloudBake account.** CloudBake is invite-only for now: request access on CloudBake's website. Every account
  starts with 5 US dollars of credit. There is no key to make: the plugin signs in with your CloudBake account.

The first time you use it, Claude Code asks you to sign in to CloudBake: your browser opens CloudBake, you click
**Allow**, and you are done. To check, ask **"Which CloudBake account am I using?"**

## Use it

- "Render frame 1 of the CloudBake sample scene and show it to me."
- "Render frames 1-120 of cave_walk.blend at 1920x1080, 128 samples, into renders/cave."
- "Make an MP4 of that render, leaving out frames 25-30."
- "Make a splat of the statue in museum.blend."
- "Convert kitchen.blend to .glb and .usdz."

Claude checks the scene, renders one test frame first and shows it to you, then asks before the rest. Each job is
also listed under Requests on CloudBake's website, and what it cost under Credits.

## Before you send a scene

Save it with Blender 5.2 or older, give it a camera, and pack its textures into the file (File › External Data ›
Pack Resources). A file can be 4 GiB, a job 2,000 frames. The job checks the scene on a CPU before any GPU
starts: a scene that cannot render stops there, with a sentence that says what to change, and costs nothing.

## What it costs

GPU time is paid from your CloudBake credit: a small test frame costs about a cent, a splat about 1.75 US dollars.
An MP4 and a convert are free. When a job ends, Claude says what it cost.

## What the plugin is

CloudBake's hosted MCP server, with sign-in through your CloudBake account, and a skill that tells Claude how to
use it well.

**Where your data goes.** The tools talk only to CloudBake. Files do not pass through them: the tools answer links
that work for one hour, and Claude Code sends and saves the files itself with curl on your computer, as the
plugin's skill describes. It sends only the .blend you name, and saves into `renders/` in your project (or the
folder you ask for). The files go to, and come back from, CloudBake's own storage on Cloudflare R2, through links
signed for one file. CloudBake keeps your account (name, email address) and a record of your jobs; uploads and what
a job made are deleted after 14 days. The tools send Claude your email address and your jobs' state, cost and
links, nothing else. CloudBake's privacy notice, linked from this listing, has the whole of it.

## License

MIT, in the LICENSE file.

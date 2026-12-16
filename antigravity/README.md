# CloudBake for Antigravity

Render Blender scenes on cloud GPUs without leaving Antigravity. Ask for frames of a .blend in your project: the file
goes to CloudBake, an NVIDIA GPU renders it with Cycles, and the frames are saved back into your project. It also
makes an MP4 of a render, a 3D Gaussian splat of a scene that you can turn around in a browser, and converts scenes
to .glb, .fbx and .usdz. It renders the scene you built; it does not generate images with AI.

## What you need

- **Antigravity**, the app or the CLI.
- **A CloudBake account.** Anyone can make one on CloudBake's website, with GitHub or Google. Every account starts
  with free credit. There is no key to make: the plugin signs in with your CloudBake account.

The first time you use it, open the MCP servers (Customizations › Installed › MCP Servers in the app, `/mcp` in the
CLI) and click **Authenticate** next to cloudbake: your browser opens CloudBake, you click **Allow**, and you are
done. To check, ask **"Which CloudBake account am I using?"**

## Use it

- "Render frame 1 of the CloudBake sample scene and show it to me."
- "Render frames 1-120 of cave_walk.blend at 1920x1080, 128 samples, into renders/cave."
- "Make an MP4 of that render, leaving out frames 25-30."
- "Make a splat of the statue in museum.blend."
- "Convert kitchen.blend to .glb and .usdz."

The agent checks the scene, renders one test frame first and shows it to you, then asks before the rest. Each job is
also listed under Renders on CloudBake's website, and what it cost under Credits.

## Before you send a scene

Save it with Blender 5.2 or older, give it a camera, and pack its textures into the file (File › External Data ›
Pack Resources). A file can be 4 GiB, a job 2,000 frames. The job checks the scene on a CPU before any GPU starts:
a scene that cannot render stops there, with a sentence that says what to change, and costs nothing.

## What it costs

GPU time is paid from your CloudBake credit: a small test frame costs about a cent, a splat about 1.75 US dollars.
An MP4 and a convert are free. When a job ends, the agent says what it cost.

## What the plugin is

- `mcp_config.json`: CloudBake's hosted MCP server. It signs in with OAuth (your CloudBake account), so nothing is
  stored in the plugin.
- `skills/render`: how to render well: check the scene, one test frame first, then the rest, and save files into
  the project with curl.

## Where your data goes

Scenes you send and the frames they make are kept in CloudBake's own storage for 14 days, then deleted. CloudBake's
privacy policy and terms are on its website.

MIT licence.

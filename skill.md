---
name: pulze
description: Pulze documentation for RenderFlow, Scene Manager, Project Dream and LayerWise. Use when answering questions about Pulze products, render farm management, setting up a render farm, job submission, render nodes, the RenderFlow API, SDKs and MCP server, scene organization in 3ds Max, Project Dream's AI image, video, upscale, 3D and audio generation (modes, models, credits, Flow Graph, Canvas, 3D-app and Photoshop plugins, Claude connector), or building and updating layered Photoshop files from render elements.
metadata:
  author: pulze
  version: "1.0"
---

# Pulze Documentation

Pulze builds software for 3D artists and studios. This skill covers RenderFlow, Scene Manager, Project Dream and LayerWise. Every page is also available as Markdown by adding `.md` to its path, and the full text of the docs is at `/llms-full.txt`. Product pages and pricing are on https://www.pulze.io, with RenderFlow facts at https://www.pulze.io/renderflow/llms.txt.

## Products

### RenderFlow
A render farm manager for studios and in-house creative teams, running on the studio's own machines, on Windows, Linux (x64 and Arm) and macOS (Arm); one farm can mix all three. RenderFlow submits, monitors and manages render jobs from 26 applications and render engines, and can add cloud machines from the studio's own Azure or AWS account. Licensed per machine rendering at the same time; monitoring and managing the farm are free.

#### Set up a farm, in this order
1. System Requirements: /renderflow/getting-started/requirements
2. Installation (one installer for every machine): /renderflow/getting-started/installation
3. Server and Nodes (make one machine the server, connect the others): /renderflow/getting-started/server-and-nodes
4. Run as a Service (unattended render nodes): /renderflow/getting-started/run-as-a-service
5. Quick Start (the same path on one page, ending with the first job): /renderflow/getting-started/quick-start

For many machines at once, use Silent Deployment instead of steps 2 and 3: /renderflow/getting-started/silent-deploy

If you can run commands on the person's machines and they want RenderFlow set up, follow https://renderflow.com/setup.md: checks, install commands for each platform, adding machines and a farm report, step by step.

#### Getting Started
- Introduction: /renderflow/introduction
- Supported Applications (versions, render engines, job types and platforms for every application): /renderflow/getting-started/supported-apps
- Other ways to install (curl or PowerShell from the farm server): /renderflow/getting-started/installation#other-ways-to-install
- Offline Licensing (Enterprise, a server with no internet access): /renderflow/getting-started/offline-licensing
- Migrating (from RenderFlow 1 or Render Manager): /renderflow/getting-started/migrating

#### Guides
Walkthroughs for one workflow from start to finish.
- Unreal and Perforce (sync Unreal projects from Perforce on every node, checked-out files shelved for the job): /renderflow/guides/unreal-and-perforce
- Deploy RenderFlow Versions (update every machine from Settings → Deploy): /renderflow/guides/deploy
- Backup, Restore and Moving the Server: /renderflow/guides/backup-and-restore
- Your Own MongoDB: /renderflow/guides/external-database

#### Scripting
- Overview: /renderflow/scripting/overview
- Shell steps: /renderflow/scripting/shell-steps
- Python steps: /renderflow/scripting/python-steps
- rf module reference: /renderflow/scripting/rf-reference
- Plugins: /renderflow/scripting/plugins

#### Developers
- Overview: /renderflow/developers/overview
- Authentication: /renderflow/developers/authentication
- REST API: /renderflow/developers/rest-api
- TypeScript SDK (`@pulze-io/renderflow`): /renderflow/developers/typescript-sdk
- Python SDK (`pulze-renderflow`, no dependencies, imports inside Maya and Houdini): /renderflow/developers/python-sdk
- CLI (`rfcli`): /renderflow/developers/cli
- Live updates over WebSocket: /renderflow/developers/websocket
- Webhooks (signed event callbacks) and notification channels: /renderflow/developers/webhooks
- MCP server: /renderflow/developers/mcp-server
- Cookbook (whole tasks in curl, Python, TypeScript and rfcli): /renderflow/developers/cookbook

#### API Reference
Generated from the farm's own published OpenAPI document (/renderflow/api-reference/openapi.json), one page per operation, with a request playground.
- Introduction: /renderflow/api-reference/introduction
- 116 operation pages at /renderflow/api-reference/[tag]/[action], for example /renderflow/api-reference/jobs/create

#### Support
- Report an issue (support package from the Error report collector, ticket, email or Discord, log locations): /renderflow/support/report-an-issue

#### Resources
- Changelog: /renderflow/changelog
- Roadmap: /renderflow/roadmap

### Scene Manager
A 3ds Max plugin for organizing scenes into setups, each with its own cameras, lighting, render settings and more. Supports batch rendering, baking setups into native 3ds Max scene states, and submitting to RenderFlow.

#### Getting Started
- Overview: /scene-manager
- Installation: /scene-manager/installation

#### Modules
- Managing Setups: /scene-manager/setups
- Camera & Framing: /scene-manager/camera-and-framing
- Lighting & Environment: /scene-manager/lighting
- Scene Control: /scene-manager/scene-control
- Render Settings: /scene-manager/rendering
- Scripting: /scene-manager/scripting
- Misc (Thumbnail, Notes, Todo): /scene-manager/misc

#### Workflows
- Bake Setups: /scene-manager/bake-setups

#### Settings
- Preferences: /scene-manager/settings

#### Reference
- Changelog: /scene-manager/changelog

### Project Dream
An AI studio for architectural visualization and 3D work. It brings the leading image, video, 3D and audio models (Pulze's own, plus Nano Banana, Seedream, Kling, Seedance, Magnific, Topaz and others) into one app. Users pick a **job type** on the left rail, choose a **model** (every job type has a default), add inputs, and press **Dream** (Ctrl + Enter). That creates a **job**, which lands in a **project** (the **Playground** by default) and costs **credits**. Pulze's own models are free with a license. Available as a web app (dream.pulze.io, also on phones), a Windows desktop app with 3D-app plugins, a Photoshop plugin, and a Claude connector.

#### Overview
- Introduction: /project-dream/index
- How it works (job types, models, jobs, projects, credits, chaining): /project-dream/how-it-works

#### Getting Started
- Quick start (viewport → Edit Image → upscale): /project-dream/getting-started/quick-start
- Installation (web vs desktop, installer, supported app versions, accounts): /project-dream/getting-started/installation
- The interface (header, job type rail, composer, Dream dock, feed, Home, phones): /project-dream/getting-started/interface

#### Job types
- Text to Image & Image to Image (prompt or viewport → new image; Creativity/Resemblance presets, Reference mood, Magic salt): /project-dream/job-types/text-and-image-to-image
- Edit Image (change an image with instructions; up to 9 inputs, mask "only change this region", Draw and annotate): /project-dream/job-types/edit-image
- Creative Upscaler (ClearVision, Magnific Creative, Magnific Precision v2, Clarity AI; "precision upscale" is Magnific Precision): /project-dream/job-types/creative-upscaler
- Character Enhancer (realistic people; auto-detected characters, selection editor, presets): /project-dream/job-types/character-enhancer
- Video (Animate Image with text/image/first & last/reference modes, Video Upscale, Edit Video): /project-dream/job-types/video
- 3D & Audio (Image to 3D Model, Audio Generation for sound effects, Music Generation): /project-dream/job-types/3d-and-audio

#### Prompts & Assets
- Prompts (instruction vs descriptive style, Enhance, Describe image, Prompt Builder, Color palette, prompt review): /project-dream/results/prompts
- Asset library (materials, references and characters to use as input images; upload, generate, save results, share with a team): /project-dream/results/asset-library

#### Results
- Working with results (feed, job card, failed jobs, result actions, viewer, artifacts): /project-dream/results/results
- Projects (Playground, Latest, Favourites, folders, team projects): /project-dream/results/projects
- Showcase (public and team galleries): /project-dream/results/showcase

#### Workspaces
- Flow Graph (node-based pipelines; node list, running, shortcuts): /project-dream/workspaces/flow-graph
- Canvas (image board, generate from a selected image, live team collaboration): /project-dream/workspaces/canvas
- Darkroom (refine one image: region edits as layers, whole-image proposals, version tree, masks, drawing layers, AI Assistant): /project-dream/workspaces/darkroom

#### Integrations
- 3D app plugins (fetch the Viewport or VFB under Connections → Plugin connections; 3ds Max, Maya, Revit, Rhino, SketchUp, Cinema 4D, Blender): /project-dream/integrations/plugins
- Photoshop (selection in, result placed back as a layer or smart object): /project-dream/integrations/photoshop
- Claude connector (https://dream-mcp.pulze.io; existing users only; jobs use the Playground and personal credits unless another project or team is named): /project-dream/integrations/claude-connector

#### Account
- Credits & licenses (pricing basis, Credit summary spending report, what's free, refunds, 7-day / 250-credit trial, Pro license seats): /project-dream/account/credits-and-licenses
- Teams (team credits and licenses, sharing projects, canvases, Darkroom sessions, graphs, showcase): /project-dream/account/teams
- Settings (language, privacy / hide 3rd-party models, MCP, app options): /project-dream/account/settings

#### Troubleshooting & Reference
- Plugin not installed (re-run the installer, or install the plugin manually per app): /project-dream/troubleshooting/plugin-not-installed
- Models (every integrated model by category and creator): /project-dream/models
- FAQ: /project-dream/faq
- Changelog: /project-dream/changelog

#### Key facts
- Fetching from 3D apps and Photoshop needs the **desktop app** (Windows) plus the plugin. The web app can't do it.
- Third-party models upload inputs to their makers. To keep only Pulze models, turn on **Settings → Privacy → Hide 3rd party models and services**.
- Failed jobs: **Retry** is free, and **Refund** deletes the job and returns its credits.
- Trial: Pulze-model results are watermarked (baked in; upgrading does not remove it from existing results), one job runs at a time, downloads and copying are locked, and results can't go to the public Showcase.
- Flow Graph, Canvas and Darkroom need a screen at least 1024 px wide.
- Credit prices change often, so point to the price shown on the Dream button and in the model picker rather than quoting numbers.

### LayerWise
A free Photoshop plugin for render elements (Photoshop 2025 or newer, Windows or macOS, a free Pulze account). LayerWise builds an organized, masked PSD from a folder of render elements, with presets for V-Ray, Corona and FStorm and any engine through your own element names, and swaps new renders into the same PSD while keeping masks, smart filters, layer styles and retouching.

#### Getting Started
- Overview: /layerwise
- How LayerWise Works: /layerwise/how-it-works
- Installation: /layerwise/installation
- The Interface: /layerwise/interface

#### Workflows
- Create New Document: /layerwise/workflows/create-document
- Update Renders: /layerwise/workflows/update-renders
- Merge Region Renders: /layerwise/workflows/merge-regions
- Multichannel EXR: /layerwise/workflows/multichannel-exr

#### Masks and Templates
- Masks (multimatte and luminance passes): /layerwise/masks
- Cryptomatte: /layerwise/cryptomatte
- Templates: /layerwise/templates
- Template Editor: /layerwise/template-editor
- Cloud Templates: /layerwise/cloud-templates

#### Tools and Settings
- Render Elements (recognized names, adding your own): /layerwise/render-elements
- Tools: /layerwise/tools
- Settings: /layerwise/settings
- AI Assistant (Claude or another AI app over a local MCP bridge): /layerwise/ai-assistant

#### Resources
- FAQ: /layerwise/faq
- Migrating from Post Manager: /layerwise/migrating-from-post-manager
- Changelog: /layerwise/changelog

## Common Tasks

### RenderFlow

- **Set up a render farm**: Install RenderFlow on every machine with the same installer, then decide in the setup wizard or with `rfsv config` which machine is the server and which are workstations or render nodes. See /renderflow/getting-started/installation and /renderflow/getting-started/server-and-nodes.
- **Submit a render job**: Use Submit to RenderFlow inside the application, or open the Submitter in RenderFlow, pick a scene, review the settings and submit. See /renderflow/getting-started/quick-start.
- **Use the REST API**: Generate an API key in Settings, then call endpoints for jobs, tasks, machines, pools and users. See /renderflow/developers/authentication and /renderflow/developers/rest-api.
- **Connect an AI assistant**: An admin turns on AI clients under Settings > Security, then connects Claude Desktop, Claude Code, Codex, Cursor, VS Code or LM Studio from Settings > AI Clients on a computer that runs RenderFlow. ChatGPT and Claude's Connectors cannot reach a farm on a private network. See /renderflow/developers/mcp-server.
- **Set up pools and groups**: Pools divide the machines; groups decide what people may do and which pools they may submit to. See /renderflow/getting-started/server-and-nodes.
- **Troubleshoot failures**: Check the task's render log, then collect an error report for support. See /renderflow/support/report-an-issue.
- **Run a script on the farm**: Add a Shell step for a command you already have, or a Python step when the work has to spread across machines. A Python declaration such as `rf.folder("plates")` becomes a field in the submitter, a command-line flag and the value, from one line. See /renderflow/scripting/overview.
- **Add a job type of your own**: Package a Python script as a plugin with a `plugin.toml` and install it once into the repository. The job type then appears in the submitter's template picker for the whole studio. See /renderflow/scripting/plugins.
- **Render Unreal projects from Perforce**: Add the server in Settings → Perforce, install `p4` on the nodes, and submit from Unreal with Tools → Submit to RenderFlow. Each node syncs the project instead of RenderFlow copying it, and checked-out files are shelved for the job. See /renderflow/guides/unreal-and-perforce.
- **Submit from code**: `POST /jobs` takes a flat per-application recipe or a step tree. On the machine running RenderFlow no credential is needed, which is how an application plugin submits; from anywhere else use an API key. See /renderflow/developers/rest-api and /renderflow/developers/cookbook.
- **Follow a job without polling**: One WebSocket at `/api/v1/socket` carries every change. The TypeScript SDK wraps it as `rf.jobs.on()`, and both SDKs have `settled()` for waiting on one job. See /renderflow/developers/websocket.
- **Get called when a render finishes**: Subscribe a URL with `POST /webhooks` for signed, retried callbacks on job, step, task and machine events. For a message to a person instead, attach a notification channel at submit time. See /renderflow/developers/webhooks.

### Scene Manager

- **Install Scene Manager**: Run the installer, then add the toolbar button in 3ds Max via Customize > Customize User Interface > Toolbars > Pulze. See /scene-manager/installation.
- **Organize 3ds Max scenes**: Create setups to manage cameras, lighting, scene visibility and render settings per shot. See /scene-manager/setups.
- **Batch render**: Press the Batch Render button in the top toolbar to render all setups with one click, or bake setups to native scene states. See /scene-manager/bake-setups.

### Project Dream

- **Try Project Dream**: Go to https://dream.pulze.io for more information and to get started.
- **Choose an AI model**: All 100+ models for images, video, 3D, audio and music are listed at /project-dream/models.
- **Turn a viewport into a photoreal image**: Use Edit Image with an instruction that says what must stay, e.g. "Make this a photorealistic render, keep the architecture exactly the same". Fetch the viewport with the desktop app, or paste or drop a screenshot. See /project-dream/getting-started/quick-start and /project-dream/job-types/edit-image.
- **Change only part of an image**: In Edit Image, paint a mask with a model tagged "Supports masking", or use Draw and annotate (works with every model) to show what goes where. See /project-dream/job-types/edit-image. For several local changes to the same image, use Darkroom: each boxed edit becomes a layer. See /project-dream/workspaces/darkroom.
- **Upscale a render for delivery**: Use the Creative Upscaler. Magnific Precision v2 stays faithful to the original; Magnific Creative adds the most detail; lower Creativity if detail gets invented. See /project-dream/job-types/creative-upscaler.
- **Make a video from a still**: Animate Image in Image to video or First & Last frames mode. Priced per second; Draft (480p preview) then Finalize in 1080p saves credits. See /project-dream/job-types/video.
- **Automate a repeated chain**: Build a Flow Graph (e.g. Plugin input → Edit Image → Creative Upscale → Image to Video), choose the target project, and press Dream. See /project-dream/workspaces/flow-graph.
- **The Dream plugin is missing in a 3D app**: Close the app, re-run the Project Dream installer and tick the app; otherwise install the plugin manually. See /project-dream/troubleshooting/plugin-not-installed.
- **Use Dream from Claude**: Add https://dream-mcp.pulze.io as a custom connector in Claude and sign in with an existing Pulze account. See /project-dream/integrations/claude-connector.

### LayerWise

- **Install LayerWise**: Install the plugin in Photoshop 2025 or newer and sign in with a free Pulze account. See /layerwise/installation.
- **Build a PSD from render elements**: Pick the render folder and a template; LayerWise sorts the passes into groups with the right blend modes and masks. See /layerwise/workflows/create-document.
- **Swap in new renders**: Update Renders replaces each render element layer with its new file and keeps everything built on top. See /layerwise/workflows/update-renders.
- **Masks from mattes**: MultiMatte and luminance passes become layer masks on the groups named by their tags; with a Cryptomatte, pick objects or materials after rendering. See /layerwise/masks and /layerwise/cryptomatte.
- **Use an AI assistant**: Open the menu → AI assistant, switch on "Let AI apps on this computer use LayerWise" (off by default, local only) and connect Claude Desktop, Claude Code or another MCP app. See /layerwise/ai-assistant.

## Support

Email support@pulze.io with the product version, operating system and logs. Questions and how-to: Discord, https://discord.gg/BxtBs9aN4E. Sales and partnerships: /contact.

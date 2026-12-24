# 深海 Shinkai Motion
### AI-Powered Animation Workspace

**Built for AI. Reviewed by Humans.**

Shinkai Motion is a browser-based animation workspace designed specifically for AI agents.

Rather than relying on traditional manual animation workflows, AI agents can operate the editor directly, create character movements, manipulate weapons, generate visual effects, inspect animations from multiple angles, detect problems, and refine their results.

The system provides a dedicated animation language (MOV), MCP integration, inverse kinematics, biomechanical constraints, weapon systems, VFX tools, and video-based motion references.

Humans remain in control of the final result: watch animations, provide feedback, request adjustments, and approve completed work through the browser interface.

Shinkai Motion is designed to make AI-assisted animation production more structured, observable, and controllable.

---

## 1. Installation

### Requirements

- Node.js 18 or newer (LTS recommended).
- Windows is supported through the included launcher.
- An MCP-compatible AI agent, or a supported API key for direct AI requests.

### Quick Start — Windows

1. Download the repository using **Code → Download ZIP**.
2. Extract the downloaded ZIP file.
3. Install Node.js 18 or newer from https://nodejs.org/.
4. Open the extracted Shinkai Motion folder.
5. Double-click `Abrir Shinkai Motion.bat`.

The editor should open automatically in your browser.

### Alternative: Terminal

Open a terminal inside the project folder and run:

```bash
npm start
```

The default browser address is:

```text
http://localhost:7777
```

Keep the terminal window open while using the editor. Closing it shuts down the server.

**Important:** Do not open `web/index.html` directly. The editor must be launched through its local server for its interface and controls to work correctly.

If the default port is occupied, Shinkai Motion can attempt to use another available port and report the address in the terminal.

---

## 2. Connecting AI Agents

Shinkai Motion is an animation environment operated by external AI agents. It does not contain its own built-in AI model.

Agents communicate with the editor through the Model Context Protocol (MCP), allowing them to access its animation tools and control the production workflow.

### Supported AI Environments

The automatic connection utility supports:

- Claude Desktop
- Claude Code
- Google Antigravity
- Gemini CLI
- Cursor
- Windsurf

Other compatible MCP agents may also connect through the available MCP interfaces.

### Automatic MCP Configuration

Shinkai Motion includes a connection utility called:

`conectar.mjs`

To run it:

```bash
node conectar.mjs
```

The utility allows you to select which supported AI applications to configure.

It automatically:

- Creates or updates MCP configuration files.
- Adds the Shinkai Motion server entry.
- Preserves existing configuration entries.
- Creates `.bak` backups before modifying existing configuration files.
- Uses the current Node.js executable and the absolute path to the server.

After configuration, restart the selected AI applications so they can discover the available tools.

### Claude Code

Claude Code can use the repository's existing `.mcp.json` configuration.

Open the Shinkai Motion folder directly in Claude Code.

Alternatively, use:

```bash
claude mcp add shinkai-motion -- node "/absolute/path/to/server.mjs" --stdio
```

Replace the example path with the actual location of your `server.mjs` file.

### MCP HTTP Connection

With the editor running, compatible agents can connect through:

```text
http://localhost:7777/mcp
```

The port may differ if the default port is already occupied.

### Direct AI Requests

You can also use the editor's **Prompt** tab.

Enter an API key from a supported provider to send animation requests directly.

Supported providers include:

- Anthropic Claude
- OpenAI
- Google Gemini
- OpenRouter
- DeepSeek
- Ollama

The API key is kept in the browser's local storage rather than being written into the project configuration files.

---

## 3. How Shinkai Motion Works

The animation workflow is designed around AI autonomy and human supervision.

### Step 1 — Describe the Desired Animation

Open the Prompt tab and describe the movement you want.

Example:

```text
Create a three-hit katana combo with realistic
weapon handling, anticipation, impact pauses,
follow-through, and green slash effects.
```

You can select the character rig, weapon, and visual effects.

### Step 2 — AI Animation Production

The connected AI agent interprets the request and uses the MOV animation language to create the animation.

It can control:

- Character poses and joint rotations.
- Keyframes and interpolation.
- Arm and leg inverse kinematics.
- Weapon positioning and orientation.
- Two-handed weapon handling.
- Animation timing and recovery.
- VFX placement and timing.

### Step 3 — Inspection and Refinement

The AI can render the character from different viewpoints, inspect weapon trajectories, evaluate joint positions, and check for animation problems.

It can refine the animation before submitting it for human review.

### Step 4 — Human Approval

Completed animations appear in the browser for review.

You can watch the result, leave comments, and choose:

- **Approve:** accept the animation.
- **Request Changes:** send feedback for the AI agent to address.

The connected agent can read the feedback and revise the animation.

### Step 5 — Export

Approved animations can be exported to Roblox through the available integration methods.

Other supported export workflows include GLB for external 3D applications.

---

## 4. Core Features

### AI-Operated Animation Language

Shinkai Motion includes a dedicated language called **MOV**.

MOV allows AI agents to describe and control animations through structured commands rather than manually interacting with every editor element.

It supports:

- Character and rig selection.
- Keyframe creation and editing.
- Joint rotation and positioning.
- IK and weapon manipulation.
- VFX generation.
- Animation timing and interpolation.
- Motion inspection and validation.
- Drawing-based animation guidance.

### Roblox Character Support

The editor supports:

- R15 humanoid rigs.
- R6 humanoid rigs.
- Custom creature rigs.

Custom creatures can be registered through `rig_import`, allowing agents to animate different skeletal structures.

Examples include spiders, bats, slimes, and bosses.

### Inverse Kinematics (IK)

The IK system provides tools for more controlled character movement.

Features include:

- Arm and leg IK.
- Automatic hand positioning.
- Two-handed weapon handling.
- Foot planting.
- Joint constraints.
- Weapon grip positioning.
- Natural wrist orientation.

The system can also identify problematic joint positions and warn when body parts or weapons intersect.

### Biomechanical Animation

Shinkai Motion includes biomechanical constraints designed to prevent common animation problems.

The system supports:

- Correct elbow and knee bending.
- Human-inspired joint constraints.
- Anime-style joint exaggeration.
- Automatic arm and weapon adjustments.
- Foot locking.
- Animation recovery and follow-through.
- Body balance inspection.

The `style real` and `style anime` commands allow agents to switch between human-like movement constraints and exaggerated animation ranges.

### Weapon Animation System

The editor includes **31 weapon templates**.

These consist of:

- 18 standard weapon types, including swords, katanas, greatswords, spears, scythes, hammers, bows, shields, pistols, and rifles.
- 13 additional futuristic weapon designs.

Weapons support different grips, orientations, attachment positions, and two-handed handling.

The system can also animate weapon trajectories and coordinate both hands around the weapon.

### Visual Effects (VFX)

Shinkai Motion includes **19 VFX templates**.

Available effect categories include:

- Weapon slash trails.
- Fire.
- Ice.
- Electricity.
- Sparks.
- Shockwaves.
- Energy auras.
- Energy beams.
- Muzzle flashes.
- Bullet trails.
- Rockets.
- Gun smoke.

Effects support customization of colors, size, duration, style, and custom PNG textures.

VFX can be synchronized with animation markers and exported for Roblox integration.

### Video-Based Motion References

Shinkai Motion can use video references to help recreate real movements as character animations.

Supported video formats include:

- MP4 (H.264).
- WebM.
- MOV (H.264).

You can upload a reference video, paste a YouTube link, or record a movement using your PC camera.

Camera recording supports clips up to 15 seconds. Keep the entire body visible in the recording.

The video-tracking workflow can detect body poses and convert them into animation keyframes.

**YouTube integration:** Without additional software, the editor can display the video alongside the character and provide the AI with its thumbnail and three frames.

For full-video downloading and motion tracking, place `yt-dlp.exe` inside the `ferramentas/` directory.

Download: https://github.com/yt-dlp/yt-dlp

### Multi-Angle Animation Inspection

The angle dome allows AI agents to inspect character positions and weapon orientations from different viewpoints.

It includes:

- 360-degree horizontal angle guidance.
- Vertical angle control.
- Live hand and weapon orientation.
- Weapon trajectory visualization.
- Previous and next pose ghosts.
- Three-dimensional movement inspection.

This makes it easier for AI agents to evaluate animations beyond a single camera perspective.

### Drawing-Based Animation Guidance

The Stroke system allows users and AI agents to define movement paths in 3D space.

Paths can describe the movement of:

- Weapon tips.
- Character hands.
- Feet.

The AI can interpret these paths numerically and use them to generate animation keyframes.

### Anime Animation Timing

Shinkai Motion includes specialized animation timing tools.

Features include:

- Anticipation.
- Impact pauses.
- Follow-through.
- Overshooting and settling.
- Hitstop.
- Anime-style held drawings through the `ontwos` command.

These tools help create more expressive combat animations and stylized movements.

### Custom Creature Animation

Beyond humanoid rigs, Shinkai Motion supports custom skeletal structures.

The `rig_import` system allows agents to register custom creatures with their own parts, joints, chains, and biomechanical definitions.

Specialized movement can be created for different creatures, including:

- Spider locomotion.
- Bat wing animation.
- Slime deformation.
- Tentacle movement.
- Custom boss animations.

### Built-in Animation Library

The project includes **249 CC0 animations** in R15 and R6 formats.

The library contains examples of:

- Walking and running.
- Jumping.
- Sword attacks.
- Punches and kicks.
- Dodging.
- Emotes.
- Climbing.
- Swimming.

These animations can be used as starting points for new animation work.

See `biblioteca/M2M_LICENCA.txt` for the applicable licensing information.

---

## 5. Exporting to Roblox

Shinkai Motion provides multiple ways to transfer animations into Roblox Studio.

### Method A — Roblox Studio Plugin

The project includes:

```text
roblox/ShinkaiMotion_Plugin.lua
```

To install the plugin:

1. Open the Lua file.
2. Copy its contents into a Script in Roblox Studio.
3. Right-click the Script.
4. Select **Save as Local Plugin**.
5. Use the plugin's **Importar aprovados** button to import approved animations.

### Method B — Roblox Studio MCP Integration

If you have a compatible Roblox Studio MCP connection, an AI agent can export animation data directly through Studio tools.

Ask the connected agent:

```text
Export the approved animations to Roblox Studio.
```

The agent can use the Studio integration to create the corresponding animation objects.

### Method C — RBXMX Files

Approved animations can also be exported as `.rbxmx` files.

Files are saved in:

```text
exportados/
```

In Roblox Studio, use **Insert from File** to import them.

### Roblox VFX Integration

Shinkai Motion can generate VFX assets inside:

```text
ReplicatedStorage.VFX.<animation_name>
```

It can also create a ModuleScript named:

```text
ReplicatedStorage.ShinkaiVFX
```

To activate the exported effects, use the following in a LocalScript:

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")

require(ReplicatedStorage.ShinkaiVFX)
    .ligarPersonagem(character)
```

Weapon models must contain Attachments with the appropriate names, such as:

- `tip`
- `base`
- `muzzle`

Animations carry VFX markers so effects can be synchronized with the corresponding animation events.

---

## 6. Exporting to Other 3D Applications

Shinkai Motion also supports GLB exports for workflows involving:

- Blender.
- Godot.
- Unreal Engine.

The exported files can be used as a starting point for additional 3D production and animation workflows.

---

## 7. AI Agent Documentation

Shinkai Motion includes dedicated documentation for AI agents.

Before creating or modifying animations, agents should read:

**`AGENTS.md`**

This document explains:

- How to connect to the MCP server.
- The MOV animation language.
- Character coordinate systems.
- Rig and joint definitions.
- IK and weapon commands.
- Biomechanical constraints.
- Creature animation.
- VFX generation.
- Rendering and inspection.
- Animation approval and export workflows.

Additional agent-specific instruction files are also included:

- `GEMINI.md`
- `CLAUDE.md`
- `llms.txt`

These files help AI agents understand the project and its available capabilities.

---

## 8. Project Structure

Main project files and directories:

```text
ShinkaiMotion/
│
├── server.mjs
├── sm.mjs
├── conectar.mjs
├── package.json
├── .mcp.json
│
├── AGENTS.md
├── GEMINI.md
├── CLAUDE.md
├── llms.txt
├── README.md
│
├── web/
├── roblox/
├── biblioteca/
├── ferramentas/
├── rigs/
├── projetos/
├── exportados/
└── videos/
```

### Important Directories

| Directory | Purpose |
|---|---|
| `web/` | Browser-based animation editor and interface. |
| `roblox/` | Roblox Studio integration plugin. |
| `biblioteca/` | Animation library and licensing information. |
| `ferramentas/` | Optional external utilities. |
| `rigs/` | Custom creature rig definitions. |
| `projetos/` | Saved animation projects. |
| `exportados/` | Generated animation and export files. |
| `videos/` | Video reference files. |

Some directories are created automatically when the server starts.

---

## 9. Troubleshooting

### The Editor Does Not Open

Check that Node.js 18 or newer is installed.

You can also start the application manually:

```bash
npm start
```

Then open:

```text
http://localhost:7777
```

### The Terminal Window Appears Frozen

Avoid clicking inside the black terminal window. Windows Console Quick Edit mode may pause the application.

If this happens, press `Esc`.

### Port 7777 Is Already in Use

Shinkai Motion can attempt to use another available port.

Check the terminal output for the actual browser address.

### An AI Agent Cannot Connect

Check that:

1. Shinkai Motion is running.
2. The MCP configuration points to the correct `server.mjs`.
3. Node.js is available.
4. The AI application has been restarted after configuration.
5. The selected MCP connection method is supported by the agent.

### Where Can I Find Logs?

Check:

```text
shinkai-log.txt
```

The file is stored in the project folder and contains application startup and runtime messages.

### Closing the Editor

Close the terminal window used to launch the editor.

The application saves its current project and shuts down its server processes.

When launched automatically through the agent CLI workflow, the server also supports automatic shutdown after 20 minutes without activity.

---

## 10. Package and Runtime Information

Shinkai Motion uses Node.js and JavaScript ES modules.

The package defines:

```bash
npm start
```

Starts the browser-based editor.

```bash
npm run mcp
```

Starts the server in MCP standard I/O mode.

The minimum supported Node.js version is 18.

The npm package is marked as private and `UNLICENSED`. This repository does not currently include an open-source license granting redistribution or modification rights.

---

## Shinkai Motion

**A workspace where AI agents create, inspect, and refine animations — while humans remain in control of the final approval.**

Built for AI. Reviewed by Humans.

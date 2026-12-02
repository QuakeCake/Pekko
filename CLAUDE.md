# Pekko

## Working rules (read first)

- **No edits or fixes without permission.** Do not change files, write code, or fix
  issues unless the user explicitly says to. When you spot a problem, explain it and
  propose a fix, then wait for a yes.
- **This is a learning project.** The user is using these sessions to learn game
  development. Explain the why behind suggestions, point to the relevant concepts and
  docs, and prefer guiding the user to do things themselves over doing them for them.

## Project

- Godot **4.7**, **C#** (.NET), Forward+ renderer, **Jolt Physics** for 3D.
- Assembly / solution: `Pekko` (`Pekko.csproj`, `Pekko.sln`).
- Display stretch: `canvas_items`, aspect `expand`. Windows rendering driver: D3D12.
- No main scene is set yet.

## Folder layout

- `Scenes/`: `.tscn` scenes
- `Scripts/`: C# scripts
- `Resources/`: `.tres` resources and assets
- `addons/`: third-party plugins (don't modify):
  - `godot-git-plugin`: Git integration in the editor
  - `godot_mcp_toolkit`: MCP server that lets Claude drive the open Godot editor and
    running game. It adds the `MCPRuntimeServer` autoload, configured in `.mcp.json`.

## Godot MCP toolkit

When the Godot editor is open with the plugin enabled, Claude can do the following
through `mcp__godot-mcp-toolkit__*` tools:
- Create and edit scenes and nodes.
- Read and write scripts.
- Change project settings and autoloads.
- Run and stop the game.
- Simulate input and take screenshots.
- Read the debugger and console logs.

The working rules above still apply: anything that changes the project needs the
user's permission first.

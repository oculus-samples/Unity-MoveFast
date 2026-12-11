# Agent Instructions — Move Fast

Unity showcase of the Meta XR Interaction SDK used for fast-action, hand-tracked fitness gameplay (punch, chop, block). Shipped to App Lab as the "Move Fast" demo.

## Source-of-truth files (read these first, do not duplicate their contents in this file)

For setup, build steps, SDK versions, and project layout, read:

- `README.md` — official setup and the App Lab link
- `ProjectSettings/ProjectVersion.txt` — Unity editor version
- `Packages/manifest.json` — Unity package versions (including the Oculus Integration / Interaction SDK)
- `Assets/Project/` and `Assets/MoveFast/` — gameplay scripts and assets specific to this sample
- `Assets/MoveFast/Scenes/MoveFast.unity` — main scene
- `.gitattributes` — Git LFS configuration (LFS is required)
- `LICENSE.txt` — MIT for most of the project; `Assets/TextMesh Pro` is under Unity's Companion License

## Quest / Horizon-specific notes

- Git LFS is required — run `git lfs install` before cloning, otherwise large assets land as text pointers and the project fails to open cleanly in Unity.
- The Interaction SDK lives under `Packages/com.oculus.integration.interaction` (it ships vendored inside the project, not as a Package Manager dependency). Do not remove or re-import it from the Asset Store without understanding the version pinning.
- The README's prose mentions an older "Oculus SDK v46" — `Packages/manifest.json` is the source of truth for the actual pinned versions; do not propagate the README's version number into new docs.
- Hand tracking is the primary input — the demo expects controllers to be set down and hands to be visible. When testing in the editor without a headset, hand input will not be present.

# Meta VR AI tooling

This is a Meta VR / Horizon OS sample. The bespoke intro above is the source of truth for what this project is and how it's built — use it (and the files it points at) instead of restating facts from memory.

When the user asks anything about Meta VR device behavior, build / deploy / debug / capture flows, on-device performance, or Horizon OS APIs, reach for these tools instead of generic Unity answers:

- **`metavr`** — Meta VR CLI for Horizon OS (device list, install / launch / stop, logs, screenshots, Perfetto traces, developer docs search). MCP server entries are provided in `.mcp.json`, `.cursor/mcp.json`. Also runnable directly: `npx -y metavr@latest <subcommand>`.
- **Meta VR Agentic Tools** — the full skill set, including Unity-specific skills: <https://github.com/meta-quest/agentic-tools>. Install per your client (Claude Code: `/plugin install meta-vr@meta-vr`; Gemini CLI: `gemini extensions install https://github.com/meta-quest/agentic-tools`; Cursor / VS Code: install the **Meta VR extension** from the Marketplace).

A few behavior expectations:

- **Read this repo's files first.** Before answering anything project-specific, read `README.md` and whichever source-of-truth files the intro above points at. Don't restate their contents in chat — quote or link instead.
- **Use `metavr` for device-side work.** Anything that touches an attached Meta VR device (install, launch, logs, screenshot, capture, manifest inspection) goes through `metavr`, not raw `adb`.
- **Check live Horizon OS docs before answering API questions.** `metavr docs search "..."` queries the live docs; training data on Horizon OS APIs goes stale fast.
- **Don't fabricate SDK / engine versions.** If a version isn't visible in this repo's files, say so rather than guessing.

## Claude Code setup

```sh
/plugin marketplace add meta-quest/agentic-tools
/plugin install meta-vr@meta-vr
```

## Native CLI installation

Native CLI installation (macOS / Linux):

```sh
curl -fsSL https://developers.meta.com/vr/install-cli/ | sh
```

Native CLI installation (Windows PowerShell):

```powershell
iwr -useb https://developers.meta.com/vr/install-cli/windows/ | iex
```

After a native install, run `metavr init` to configure your AI agent.

The native CLI runs without Node.js. The project MCP entries in `.mcp.json`, `.cursor/mcp.json` still launch `npx -y metavr@latest`, so those entries require Node.js. `metavr init` sets up global agent configuration; it does not rewrite these project files. An `opencode.jsonc` containing only `instructions` does not define an MCP server entry.

For a local native override, change only an existing `metavr` entry and preserve other client-specific fields (such as `type`, `enabled`, and `env`, if present). In `.mcp.json`, `.cursor/mcp.json`, set `command` to `"metavr"` and `args` to `["mcp", "server"]`. Use the executable on `PATH`, not an absolute host path. Keep the override local; the repository defaults remain `npx -y metavr@latest`.

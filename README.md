![MoveFast Banner](./Media/CoverArtHero(MiniLandscape).png "MoveFast")

# Move Fast
This is a demonstration for developers of the capabilities of the [Interaction SDK](https://assetstore.unity.com/packages/tools/integration/meta-xr-interaction-sdk-265014) for fast-action fitness types of apps.

A short experience that lets you get a fun workout trying to punch, chop and block using your real hands!

# AppLab
You can find Move Fast on AppLab:

[https://www.meta.com/experiences/move-fast/6087525674710349/](https://www.meta.com/experiences/move-fast/6087525674710349/)

## Licenses
The majority of MoveFast is licensed under [MIT LICENSE](./LICENSE.txt), however files from [Text Mesh Pro](http://www.unity3d.com/legal/licenses/Unity_Companion_License) are licensed under their respective licensing terms.

## Getting started

First, ensure you have Git LFS installed by running this command:
```sh
git lfs install
```

Then, clone this repo using the "Code" button above, or this command:
```sh
git clone [insert url for move fast]
```

All of the actual project files are in Assets/Project. This folder includes all scripts and assets to run the sample, excluding those that are part of the Interaction SDK.
The project includes v46 of the Oculus SDK, including the Interaction SDK. You can find the Interaction SDK in [Packages/com.oculus.integration.interaction](meta_004_unity/Packages/com.oculus.integration.interaction).

To run the sample, open the project folder in *Unity 2022.3.22f1* or newer and load the [Assets/MoveFast/Scenes/MoveFast.unity](meta_004_unity/Assets/MoveFast/Scenes/MoveFast.unity) scene.

## Meta VR AI tooling

This repo provides Meta VR AI tooling through `AGENTS.md`, `.mcp.json`, `.cursor/rules/`, and client-specific instruction files. Use the `metavr` MCP server and Meta VR skill set; install the **Meta VR extension** for VS Code/Cursor separately.

Full toolchain (including Unity skills and per-client install instructions): <https://github.com/meta-quest/agentic-tools>

With Node.js installed, run the current CLI and configure your AI agent:

```sh
npx -y metavr@latest init
```

Or install the native Meta VR CLI from the public installer:

macOS / Linux:

```sh
curl -fsSL https://developers.meta.com/vr/install-cli/ | sh
```

Windows PowerShell:

```powershell
iwr -useb https://developers.meta.com/vr/install-cli/windows/ | iex
```

After a native install, run `metavr init` to configure your AI agent.

The native CLI runs without Node.js. The project MCP entries in `.mcp.json`, `.cursor/mcp.json` still launch `npx -y metavr@latest`, so those entries require Node.js. `metavr init` sets up global agent configuration; it does not rewrite these project files. An `opencode.jsonc` containing only `instructions` does not define an MCP server entry.

For a local native override, change only an existing `metavr` entry and preserve other client-specific fields (such as `type`, `enabled`, and `env`, if present). In `.mcp.json`, `.cursor/mcp.json`, set `command` to `"metavr"` and `args` to `["mcp", "server"]`. Use the executable on `PATH`, not an absolute host path. Keep the override local; the repository defaults remain `npx -y metavr@latest`.

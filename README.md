<p align="center">
  <img src="docs/images/banner.svg" alt="nvidia-MCP — Your TV. Your assistant. Local control." width="100%">
</p>

<p align="center">
  <a href="https://github.com/glasgowm148/nvidia-MCP/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/glasgowm148/nvidia-MCP/ci.yml?branch=main&amp;style=flat-square&amp;label=CI" alt="CI status"></a>
  <a href="https://github.com/glasgowm148/nvidia-MCP/releases"><img src="https://img.shields.io/github/v/release/glasgowm148/nvidia-MCP?include_prereleases&amp;style=flat-square&amp;color=6ee7b7" alt="Latest release, including prereleases"></a>
  <a href="pyproject.toml"><img src="https://img.shields.io/badge/Python-3.11%2B-7dd3fc?style=flat-square" alt="Python 3.11 or newer"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-c4b5fd?style=flat-square" alt="MIT license"></a>
  <a href="https://www.agensi.io/skills/nvidia-shield-kodi-troubleshooter"><img src="https://img.shields.io/badge/Agensi-Free_skill-6ee7b7?style=flat-square" alt="NVIDIA Shield &amp; Kodi Troubleshooter — free skill on Agensi"></a>
  <a href="https://glama.ai/mcp/servers/glasgowm148/nvidia-MCP"><img src="https://glama.ai/mcp/servers/glasgowm148/nvidia-MCP/badges/score.svg" alt="nvidia-MCP MCP server – quality and maintenance score on Glama"></a>
</p>

Give Codex, Claude Code or another local MCP assistant access to **one TV you choose**. Ask it to check why Kodi stopped playing, find an add-on setting or help rebuild your Bingie Home screen. It runs on your computer and starts read-only.

[Setup prompt](#one-prompt-for-both) · [Device support](docs/compatibility.md) · [Example requests](#what-you-can-do) · [Tools](docs/tools.md) · [Guides](https://glasgowm148.github.io/nvidia-MCP/)

## Quick start

You need Kodi on the TV, a computer on the same home network and an assistant that can run commands, edit files and use local MCP tools. Keep the remote nearby to approve the first connection. The assistant handles the computer setup and explains where to find the TV’s IP address.

| Your TV | Setup guide |
| --- | --- |
| NVIDIA Shield | [Network debugging and Kodi](docs/android-tv.md#nvidia-shield). This is the hardware used for live testing. |
| Android TV or Google TV | [Network or wireless debugging](docs/android-tv.md#android-tv--google-tv) |
| Fire TV or Firestick | [Android-based Fire OS](docs/android-tv.md#fire-tv--firestick-fire-os). Vega OS is unsupported. |
| Apple TV | [Experimental tvOS setup](docs/apple-tv.md). No ADB. |

**Which setup do I need?** The prompt below connects nvidia-MCP and the optional [Kodi Manager dashboard](#optional-kodi-manager-companion). For nvidia-MCP alone, ask your agent to follow the [computer setup guide](docs/agent-setup.md) and skip the dashboard. For browser access alone, [install Kodi Manager in Kodi](https://github.com/glasgowm148/kodi-manager#quick-start).

## One prompt for both

Copy this whole block into your assistant. It can clone the repo for you. If you prefer to clone it first, run `git clone https://github.com/glasgowm148/nvidia-MCP.git` and open that folder in your assistant.

```text
Set up nvidia-MCP on this computer and Kodi Manager on my TV.
Clone https://github.com/glasgowm148/nvidia-MCP if needed.
Follow docs/agent-setup.md and docs/companion.md in that repo.

Ask which TV I use, then walk me through its menus one step at a time.
Explain how to find the IP address and enable Kodi HTTP control and
debugging where applicable. Use the tvOS guide for Apple TV. Wait for
my reply after each step. Ask for the IP on its own, then each required
port separately. Reuse what I have told you. Never scan my network.

Handle the computer setup, downloads and supported TV navigation.
Preserve my other MCP servers. Target only this TV and never interrupt
playback. Use private input for pairing codes, passwords and tokens.

Verify the MCP connection can read the TV and Kodi. Then check for
Kodi Manager in the active profile. Reuse a supported install. Back up
customisations before replacement and ask before any downgrade.
For a fresh install use Kodi’s native installer with the existing Bingie
repository or the following File Manager source
https://glasgowm148.github.io/kodi-manager/

Guide me through enabling Allow LAN access in Kodi Manager’s Dashboard
settings. Connect the active profile privately, verify read-only access
and give me the browser address. Ask before enabling writes. Leave writes
and provider browsing off when finished. If I ask for voice search, check
Manager 0.7.43+ and its identity first. Explain any required permission
and ask before changing it. Prefer the on-device voice permission if
available. Keep existing voice settings unless I request a change.
```

Once the connection works, try **“Read the Kodi playbook and check my setup. Tell me what’s wrong before changing anything.”**

[TV menu steps](docs/setup.md) · [Trouble connecting?](docs/troubleshooting.md) · [Already have nvidia-MCP? Add Kodi Manager](docs/companion.md#ask-your-agent-to-install-kodi-manager)

## What you can do

| Ask your assistant | What it can check |
| --- | --- |
| “Why did playback stop? Leave the TV as it is.” | Current player state, add-on versions, recent errors and Android crash reports. |
| “How much storage is left on the Shield?” | Free space on Android storage and relevant errors in Kodi’s logs. |
| “Show me what this repair would change.” | A proposed change, the files it affects and the backup and undo steps for supported repairs. |
| “Which player opens films from this widget?” | With [Kodi Manager](#optional-kodi-manager-companion), trace the playback path from the skin through the metadata helper. |

### Setting up Bingie

Use the [Bingie setup prompt](https://github.com/glasgowm148/skin.bingie/blob/main/docs/getting-started.md#use-an-agent) once you’re connected. Tell the agent which Kodi profile and video add-on you use. For example, ask it to put Continue Watching first and add separate movie and TV watchlists to My List.

On supported Android devices, the agent can use the on-screen editor when direct layout edits are unavailable. It should check the actual folders, show the proposed changes and keep a backup. [Bingie’s install guide](https://github.com/glasgowm148/skin.bingie#install) covers the Kodi 21 and 22 repositories.

## How it connects

```mermaid
flowchart LR
    A[Your assistant] -->|MCP over stdio| B[nvidia-MCP on your computer]
    B -->|ADB and Kodi HTTP| C[Android TV or Fire OS]
    B -.->|Optional dashboard API| D[Kodi Manager in Kodi]
```

Each server instance targets one configured device. Apple TV has a separate opt-in connection. The server needs no cloud account. Store credentials and recovery files privately on your computer.

## Optional Kodi Manager companion

[Kodi Manager](https://github.com/glasgowm148/kodi-manager) runs inside Kodi. It adds a browser dashboard, live settings, cached rows, configuration checkpoints and playback routing.

**Already use Bingie?** Select **Skin settings → Companion setup → Install Kodi Manager**. Your Bingie repository already includes it. If you already have Manager, [connect the active profile](docs/companion.md#3-connect-it-to-your-assistant--on-the-computer) and keep your installation.

| Check device and service health | Trace playback through add-ons |
| --- | --- |
| [![Kodi Manager dashboard showing an example of the read-only overview](docs/images/manager-dashboard.png)](docs/images/manager-dashboard.png) | [![Example playback path with the selected skin, metadata helper and player](docs/images/manager-pipeline.png)](docs/images/manager-pipeline.png) |

*Both screenshots show Kodi Manager with demo data.* [Watch the 45-second settings demo](https://github.com/glasgowm148/kodi-manager/raw/refs/heads/main/docs/media/settings-demo.mp4) · [Walkthrough and captions](https://github.com/glasgowm148/kodi-manager/blob/main/docs/demo.md)

Repository installs receive preview updates through Kodi’s update settings. For an offline install, see the [bundled ZIP instructions](docs/companion.md#offline-or-pinned-zip-installation).

## Making changes

Writes and provider browsing have separate opt-ins. Start with both off. Disruptive tools check playback and the foreground app, and stop if they can’t tell whether the TV is in use. Manager edits also require the active profile’s permission. Direct layout writes depend on reviewed Bingie and Skin Shortcuts versions and file hashes.

Use a trusted home network. Keep logs, tokens and backups private. Read [operation rules](docs/configuration.md), [repair workflows](docs/repairs.md), [APK upgrades and recovery](docs/apk-upgrades.md) or [Apple TV limits](docs/apple-tv.md) before making changes.

## Tool reference

The default profile exposes 10 everyday tools, or 9 on Apple TV. Use the full profile for advanced file and APK repairs. The `nvidia://playbook` resource and `audit_kodi` prompt guide troubleshooting.

[Tool catalogue](docs/tools.md) · [Apple TV capabilities](docs/apple-tv.md#what-matches-the-shield-workflow) · [Prerelease 0.5.15](https://github.com/glasgowm148/nvidia-MCP/releases/tag/v0.5.15)

## Agent skill

[`skills/nvidia-shield-kodi`](skills/nvidia-shield-kodi/SKILL.md) is a standard `SKILL.md` skill that
tells an agent when to use these tools and how to stay safe with them: triage order, common
playback/audio/add-on recipes, write and undo rules, and the setup flow when the server is missing.
Install the skill free from [Agensi](https://www.agensi.io/skills/nvidia-shield-kodi-troubleshooter),
or copy the folder into your agent's skills directory (for example `~/.claude/skills/`). It contains
only instructions and needs this MCP server installed.

## Practical guides

- [Set up Bingie Home, search and watch history](https://github.com/glasgowm148/skin.bingie/blob/main/docs/getting-started.md#use-an-agent) with a copyable prompt and the TV menu editor.
- [Use an AI assistant with Kodi on Shield](https://glasgowm148.github.io/nvidia-MCP/ai-kodi-nvidia-shield/)
- [MCP tools vs ADB and JSON-RPC](https://glasgowm148.github.io/nvidia-MCP/nvidia-mcp-vs-adb-json-rpc/)
- [Diagnose playback problems](https://glasgowm148.github.io/nvidia-MCP/diagnose-kodi-playback/)

## Documentation

See the [documentation index](docs/README.md) for the full list of guides.

| I want to… | Guide |
| --- | --- |
| Set up a TV and assistant | [TV preparation](docs/setup.md) · [Agent setup](docs/agent-setup.md) |
| Connect Android / Fire TV or Apple TV | [Android / Fire OS](docs/android-tv.md) · [Apple TV](docs/apple-tv.md) |
| Use the dashboard and live settings | [Kodi Manager companion](docs/companion.md) |
| Configure access or repair a problem | [Configuration](docs/configuration.md) · [Repairs](docs/repairs.md) |
| Check support or reuse the Python code | [Compatibility](docs/compatibility.md) · [Library](docs/library.md) |

### Local verification

Run the offline checks from a checkout before connecting a device. The suite uses synthetic credentials and local fixtures.

```sh
python3 -m pytest -q
ruff check --no-cache .
CHECK_DIST="$(mktemp -d)"
python3 -m build --outdir "$CHECK_DIST"
python3 scripts/check_release.py "$CHECK_DIST"/*.whl "$CHECK_DIST"/*.tar.gz
```

Keep `NVIDIA_MCP_ALLOW_WRITES=0` and `NVIDIA_MCP_ALLOW_PLUGIN_BROWSE=0` for the first live
connection. The server targets one explicitly configured device and will not discover or scan
other devices. Read [operation rules](docs/configuration.md) before enabling either capability.

[Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md) · [Security](SECURITY.md) · [MIT license](LICENSE).
This community project is independent of NVIDIA, the Kodi Foundation and add-on authors.

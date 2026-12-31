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

<p align="center"><a href="https://glasgowm148.github.io/nvidia-MCP/"><strong>Website &amp; practical guides</strong></a></p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#one-prompt-for-both">Agent setup prompt</a> ·
  <a href="#what-you-can-do">Features</a> ·
  <a href="#optional-kodi-manager-companion">Kodi Manager</a> ·
  <a href="#documentation">Documentation</a>
</p>

**Diagnose Kodi problems with your AI assistant.** nvidia-MCP runs on your computer and lets an MCP
assistant inspect Kodi, diagnose playback problems, preview repairs and apply changes with backups.
It uses public ADB and Kodi HTTP interfaces on NVIDIA Shield, Android TV, Google TV and Android-based
Fire TV. Apple TV support is experimental. No cloud account is required for the server.

**Start here:** [Copy the guided setup prompt](#one-prompt-for-both).
You do not need the TV's IP yet; the agent explains where to find it.

> [!NOTE]
> **0.5.14 prerelease.** Read-only by default. Live evidence comes from one customized Shield;
> Fire OS, Google TV and Apple TV hardware validation is pending. See [compatibility](docs/compatibility.md).

## What you can do

- Inspect Kodi's version, profile, skin, add-ons, playback state and redacted logs.
- Diagnose Android apps, connection readiness and native crashes; capture the TV screen.
- Preview configuration repairs, then apply and undo them with checksum checks and private backups.
- Inspect and upgrade local Android APKs with optional SDK tooling and recovery bundles.
- Use optional [Kodi Manager](#optional-kodi-manager-companion) for live settings, playback routing,
  cached rows, configuration checkpoints and reviewed Bingie layouts.

The `nvidia://playbook` resource and `audit_kodi` prompt guide focused audits.
The default profile shows 10 everyday tools (9 on Apple TV, which has no ADB). Your agent can
enable the full profile for advanced file/APK repair; see the [tool reference](docs/tools.md) for profiles, permissions and limits.

## Quick start

You need a computer, an assistant app that supports **local MCP tools**, and a TV on the same
home network. Your assistant needs permission to run commands and edit files on the computer;
it installs Python 3.11+ and other tools if needed. A browser chat alone cannot do this setup.

1. **Give your agent one prompt.**
   - Copy the [complete setup request](#one-prompt-for-both) below.
   - No IP address or technical checklist is needed before you start.
2. **Answer the agent's questions.**
   - It asks which TV/device you use and gives the matching menu steps.
   - It explains how to find the IP, enable debugging where applicable, and enable Kodi remote control.
   - Reply after each step; the agent waits before continuing.
3. **Approve the connection and let setup finish.**
   - Select **Allow** on the TV when asked, or enter a pairing code through private input.
   - The agent verifies nvidia-MCP, then installs and connects Kodi Manager.
   - Once it confirms both work, ask: **“Read the Kodi repair playbook and audit Kodi without interrupting anything.”**

### One prompt for both

Use an assistant that can run commands, edit files and use local MCP tools on your computer.
Have Kodi installed, keep your TV remote handy, and connect the TV and computer to the same home network.

- **Copy and paste.**
  - Expand **Show the setup prompt to copy** below and copy the whole text box into your agent.
  - No editing is needed. **You do not need to know the TV's IP address yet.**
- **Follow the conversation.**
  - The agent asks which TV you have, then explains the relevant settings and IP-address menus.
  - Reply after each step. It waits for missing details and permission prompts before continuing.
  - One prompt starts the setup; you will still answer questions and use the TV remote when needed.

<details>
<summary><strong>Show the setup prompt to copy</strong></summary>

```text
Help me set up nvidia-MCP on this computer, then install and connect
Kodi Manager on my TV:
https://github.com/glasgowm148/nvidia-MCP
https://github.com/glasgowm148/kodi-manager

Read nvidia-MCP's docs/agent-setup.md and docs/companion.md first.
If not already known, first ask which TV/device I use. Do not assume I
know its IP address or have enabled debugging. Ask one short question
at a time. Explain the exact menus for my device, what to select and
what information to read back. Guide my device's TV preparation, including
debugging where applicable, finding its IP and enabling Kodi HTTP control.
For Apple TV, use the separate tvOS instructions. If a menu differs,
ask what I see. Wait for my reply before moving to the next TV step.
Do not invent connection details or scan my network.
Ask for the IP address on its own and wait for my answer. Only then ask
about a required port in a separate reply. Never request the IP and port
together, even as an optional extra. Ask about Kodi's HTTP port and any
Wireless debugging pairing port in separate replies too. Reuse details
I have already supplied.

Once TV preparation is ready:
1. Install and configure nvidia-MCP. Verify the actual MCP connection
   can read my TV and Kodi before continuing.
2. Install Kodi Manager from https://glasgowm148.github.io/kodi-manager/
   using Kodi's native installer. Check the installed version first. Reuse a
   supported installation and back up any customizations before replacing it.
   Never downgrade to the bundled ZIP without my explicit approval.
3. Connect the active profile's Manager token privately. You cannot change
   Kodi Manager's own settings, so ask me to turn on Allow LAN access under
   Kodi Manager → Configure → Dashboard. Then give me its browser address
   and verify read-only Manager access.

Handle computer commands, downloads and supported TV navigation yourself.
Ask me for details or TV actions your tools cannot obtain or complete.
Request passwords, tokens and pairing codes only through private input.
Preserve my other MCP servers and settings. Target only my specified TV
and never interrupt playback. Enable only writes needed for setup;
finish with write mode and provider browsing off.
If I ask for Bingie voice search, check for Manager 0.7.43 or newer and
a successful identity check before setup. Explain that voice needs write
access and leave it off unless I explicitly opt in.
Continue both setup stages in this conversation, waiting for my replies
whenever information or permission is needed.
```

</details>

- **Full instructions**
  - [TV menu steps](docs/setup.md), if you prefer to prepare the TV yourself.
  - [Firestick / Fire TV](docs/android-tv.md#fire-tv--firestick-fire-os),
    [Shield](docs/android-tv.md#nvidia-shield) and
    [Android TV / Google TV](docs/android-tv.md#android-tv--google-tv).
  - [Apple TV setup](docs/apple-tv.md), experimental.
  - [Troubleshooting](docs/troubleshooting.md).

Vega OS Firesticks are unsupported; check the [device guide](docs/android-tv.md).

## How it connects

```mermaid
flowchart LR
    A[Your assistant] -->|MCP · stdio| B[nvidia-MCP on your computer]
    B -->|ADB + Kodi HTTP| C[Android TV or Fire OS / Kodi]
    B -.->|Optional settings and layout API| D[Kodi Manager inside Kodi]
```

Each server instance targets one explicitly configured device. Apple TV uses an opt-in backend and
separate configuration. Credentials and recovery files stay in your private local storage.

## Optional Kodi Manager companion

[Kodi Manager](https://github.com/glasgowm148/kodi-manager) runs inside Kodi and adds a browser dashboard,
live add-on settings, playback pipeline inspection and supported Bingie layout editing.

![Kodi Manager overview with six device and service status cards](docs/images/manager-dashboard.png)

<details>
<summary>Playback setup: routing, scraper connections and integrations</summary>

![Kodi Manager playback setup showing the skin, metadata helper, selected player, routing evidence and account integrations](docs/images/manager-pipeline.png)

</details>

*Current optional companion UI, captured with synthetic demo data in view-only mode. The MCP server itself is a stdio service.*

<details>
<summary><strong>Watch Kodi Manager: find an add-on setting (45-second demo)</strong></summary>

![Captioned Kodi Manager walkthrough: search for quality, open the matching add-on and compare the saved value with its default](https://raw.githubusercontent.com/glasgowm148/kodi-manager/main/docs/media/settings-demo.gif)

[Download the shareable MP4](https://github.com/glasgowm148/kodi-manager/raw/refs/heads/main/docs/media/settings-demo.mp4) · [Text walkthrough and captions](https://github.com/glasgowm148/kodi-manager/blob/main/docs/demo.md)

*This shows the optional browser dashboard. Silent, edited capture with synthetic data in view-only mode; no TV was connected.*

</details>

- **Already using nvidia-MCP?**
  - Ask your agent: **“Install Kodi Manager and connect it to nvidia-MCP.”**
  - Follow [agent-assisted setup](docs/companion.md#ask-your-agent-to-install-kodi-manager).
- **Only want the browser dashboard?**
  - Follow [Kodi Manager's TV remote steps](https://github.com/glasgowm148/kodi-manager/blob/main/docs/setup.md#1-add-the-download-source--inside-kodi).
  - Install from its Kodi repository; no computer file transfer is needed.
- **Need an offline or pinned version?**
  - Use the [bundled ZIP instructions](docs/companion.md#offline-or-pinned-zip-installation).

Repository installations receive preview updates through Kodi's update settings.

## Making changes

**Writes and provider browsing have separate opt-ins.** Inspect and preview before enabling changes.
Disruptive tools check playback and the foreground app; unknown viewing state blocks them. Manager
writes also require its own write mode. Layout editing requires reviewed Bingie / Skin Shortcuts
versions **and source hashes**; unknown variants stay view-only.

Use a trusted LAN and keep credentials, logs and backups private. Repair tools have platform-specific
limits; the optional Android profile-relaunch helper needs separate private deployment.
See [operation rules](docs/configuration.md), [repair workflows](docs/repairs.md),
[APK recovery](docs/apk-upgrades.md) and [Apple TV limits](docs/apple-tv.md).

## Tool reference

The complete [generated tool catalogue](docs/tools.md) lists Android/Shield tools and access gates.
Apple TV has a separate [capability table](docs/apple-tv.md#what-matches-the-shield-workflow).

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

### Local verification

Run the offline checks from a checkout before connecting a device. The suite uses synthetic
credentials and fixtures; it does not contact a TV:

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

Start with the [documentation index](docs/README.md), or go directly to:

| I want to… | Guide |
| --- | --- |
| Set up a TV and assistant | [TV preparation](docs/setup.md) · [Agent setup](docs/agent-setup.md) |
| Connect Android / Fire TV or Apple TV | [Android / Fire OS](docs/android-tv.md) · [Apple TV](docs/apple-tv.md) |
| Use the dashboard and live settings | [Kodi Manager companion](docs/companion.md) |
| Configure access or repair a problem | [Configuration](docs/configuration.md) · [Repairs](docs/repairs.md) |
| Check support or reuse the Python code | [Compatibility](docs/compatibility.md) · [Library](docs/library.md) |

[Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md) · [Security](SECURITY.md) · [MIT license](LICENSE).
Independent project; not affiliated with NVIDIA, the Kodi Foundation or any add-on author.

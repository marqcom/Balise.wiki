*🇫🇷 [[Version française|Installer-Balise]]*

# Installation

Balise needs two things: an AI assistant (Claude Code) and Balise itself.

## 1. Install Claude Code (once)

| System | Command |
|---|---|
| Windows (PowerShell) | `irm https://claude.ai/install.ps1 \| iex` |
| macOS / Linux | `curl -fsSL https://claude.ai/install.sh \| bash` |
| Any system with Node.js 18+ | `npm install -g @anthropic-ai/claude-code` |

Then run `claude` once in a terminal and follow the login steps.

> **No Claude account?** You can still use Balise with an Anthropic-compatible API (DeepSeek, OpenRouter, Ollama…) or another command-line AI (Codex, Gemini…). See [[Connections and tools|Connections-and-tools]].

## 2. Install Balise

The one-line installers are the easiest: they download the latest version, install it for your user only (no admin rights) and avoid the security warnings.

| System | Recommended |
|---|---|
| **Windows 10/11** | In PowerShell: `irm https://raw.githubusercontent.com/marqcom/Balise/main/scripts/install-windows.ps1 \| iex` |
| **macOS 11+** (Intel & Apple Silicon) | In Terminal: `curl -fsSL https://raw.githubusercontent.com/marqcom/Balise/main/scripts/install-macos.sh \| bash` |
| **Linux** (x86_64) | `curl -fsSL https://raw.githubusercontent.com/marqcom/Balise/main/scripts/install-linux.sh \| sh` |

You can also download a file from the **[latest release](https://github.com/marqcom/Balise/releases/latest)**:

- **Windows**: `Balise_x.y.z_x64-setup.exe`. Balise is not code-signed yet, so SmartScreen shows *Unknown publisher*: click **More info › Run anyway**.
- **macOS**: `Balise_x.y.z_universal.dmg`, drag Balise to Applications. On first launch macOS blocks it (the app is not notarized): click **Done**, then **System Settings › Privacy & Security › Open Anyway**.
- **Linux**: `.deb` (Ubuntu, Debian, Mint), `.rpm` (Fedora, openSUSE) or `.AppImage` (any distribution). Only the AppImage updates itself.

## 3. First launch

On first launch, Balise looks for the folders where you already used Claude Code and offers to import them as projects. You can skip this and add projects later.

Then:

1. Create a project with **+ New project** (see [[Projects and spaces|Projects-and-spaces]]).
2. Click **Start AI** on the project page.
3. Type what you want in the chat and press **Enter**.

## Updates

Balise checks for a new version when it starts. When one is available, you can install it in one click (the download is verified with a signature) or later. The current version and the **Check for updates** button are in **Settings › About**.

## Uninstall

- **Windows**: Settings › Apps › Balise › Uninstall.
- **macOS**: drag Balise from Applications to the Trash.
- **Linux**: remove the package (`sudo apt remove balise` / `sudo dnf remove balise`) or delete the AppImage.

Your data (projects, tasks, settings) stays in the data folder until you delete it: `%APPDATA%\Balise` on Windows, `~/Library/Application Support/Balise` on macOS, `~/.local/share/Balise` on Linux. Your own project folders are never touched.

---
Next: [[Projects and spaces|Projects-and-spaces]] →

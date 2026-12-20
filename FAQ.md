*🇫🇷 [[Version française|Questions-fréquentes]]*

# FAQ and troubleshooting

## Installation

**Windows says "Windows protected your PC" / Unknown publisher.**
Balise is not code-signed yet. Click **More info › Run anyway**, or use the one-line installer from [[Installation]], which avoids the warning.

**macOS says Balise "can't be opened".**
The app is not notarized by Apple yet. Click **Done**, then **System Settings › Privacy & Security › Open Anyway**. The one-line installer avoids this.

**Linux: the AppImage doesn't start.**
Older AppImages need FUSE 2. The one-line Linux installer works without it. Otherwise install `libfuse2` (Ubuntu/Debian) or use the `.deb` / `.rpm` package.

## Sessions

**"Claude Code isn't connected".**
Click **Open in a terminal** in the message, then follow Claude Code's login steps (or run `claude` once in any terminal). Then start a new session.

**The AI asks for permission all the time.**
Pick a more permissive mode with the button under the message box (for example **Edits accepted**), and use **Always allow for this session** for repeated commands. See [[Chat view|Chat-view]].

**Can I use Balise without a Claude subscription?**
Yes: add an Anthropic-compatible provider (DeepSeek, OpenRouter, Ollama…) or another command-line AI (Codex, Gemini CLI) in [[AI connections|Connections-and-tools]].

**I prefer Claude Code's terminal.**
**Settings › Terminal and preview › Session display › Terminal**. You can also open a single conversation in a terminal with the terminal button of the chat.

**Where are my conversations?**
Claude Code stores them in `~/.claude/projects`. Balise reads them from there: the **Conversations** page and each project's **Conversations** tab list them, and you can resume any of them.

## Data and privacy

**Does Balise send my data anywhere?**
No. No telemetry, no account, no intermediate server. Balise only launches the AI tool installed on your computer, which talks to its provider as usual. Update checks download the release information from GitHub.

**Where is Balise's data?**
`%APPDATA%\Balise` on Windows, `~/Library/Application Support/Balise` on macOS, `~/.local/share/Balise` on Linux (**Settings › Data › Data folder**). API keys are in the system keychain.

**Can Balise delete my files?**
Balise itself never deletes your files without asking, and what it deletes goes to the **Trash**. The AI, however, does what you allow it to: keep projects under Git and make regular [[backups|Backup-and-restore]].

## Help

- Questions, ideas, feedback: [Discussions](https://github.com/marqcom/Balise/discussions).
- A bug: open an [issue](https://github.com/marqcom/Balise/issues/new) with your system, Balise version (**Settings › About**) and the steps to reproduce it.

---
← [[Keyboard shortcuts|Keyboard-shortcuts]] · [[Home]]

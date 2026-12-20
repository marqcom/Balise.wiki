*🇫🇷 [[Version française|Connexions-et-outils]]*

# Connections and tools

## AI connections

![AI connections](images/en/connections.png)

The **AI connections** page (command palette › *AI connections*, or **Settings › Terminal and preview › AI connection**) chooses which AI drives your sessions.

- **Claude subscription** (Pro, Max, Team or Enterprise) is the default: **Sign in** with your Claude account, **Test** checks the connection for real.
- **+ Add a connection**:
  - **Anthropic-compatible providers** (DeepSeek, OpenRouter, Kimi, GLM, Ollama…): sessions still run Claude Code, only the model behind it changes. Choose the provider and paste your **API key** (a link helps you get one).
  - **Another command-line tool** for OpenAI, Google or Mistral (Codex, Gemini CLI, Vibe): it opens in the tab instead of Claude Code (in a terminal).
- The **default** connection is used for new sessions; you can pick another one for a single session (arrow next to **Start AI**), per [[agent|Agents]] or per [[automation|Automations]].

API keys are stored in your system's keychain (Windows Credential Manager, macOS Keychain, Linux Secret Service), never in plain text.

The **Usage** button at the top of the window shows how much of your AI plan you have used.

## Tools

![Tools page](images/en/tools.png)

The **Tools** page (command palette › *Tools*) gathers what the AI can use on this computer:

- **Machines (SSH)**: the hosts from your `~/.ssh/config`, with a real connection test (address, port, SSH server, and optionally your key), and your SSH keys (generate one, open the folder). Linked machines appear in the sidebar and on project pages: click one to open a terminal on it.
- **Git and GitHub**: your Git identity (name and email used in commits) and your GitHub account, connected through GitHub CLI (`gh`), so the AI can create repositories and pull requests. Balise offers to install GitHub CLI if it is missing.
- **MCP servers**: the extra tools connected to Claude Code, with a health check; **Add an MCP server** to connect a new one.
- **Skills**: turn a skill off (the AI no longer sees it, nothing is deleted) or delete it (it goes to the Trash).
- **Plugins**: turn plugins on or off, or uninstall them. Changes apply to new sessions.

To allow a key on a server, add its public key to the server's `~/.ssh/authorized_keys` file.

---
← [[Agents]] · Next: [[Settings]] →

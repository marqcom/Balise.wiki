*🇫🇷 [[Version française|Agents-IA]]*

# Agents

An agent is a **ready-to-use AI profile**: a role, instructions, a connection, a model, permissions and a starting prompt. One click launches it in a project, already briefed.

![Agents page](images/en/agents.png)

## Use an agent

- On the **Agents** page, click **Run** on an agent's card: it starts in the current project.
- Or from a project: the arrow next to **Start AI** lists your agents.
- Each card shows its connection, its permissions, the projects it is available in, and how often it ran.

## Start from a template

Ready-made templates: **Code reviewer**, **Debugger**, **Documentation writer**, **Architect**, **Tester**. Click **+** on a template to add it, then adapt it to your needs.

## Create or edit an agent

![Agent editor](images/en/agent-editor.png)

- **Name**, **short description** and **appearance** (icon and color).
- **Role and instructions**: who the agent is and how it works (*"You are a demanding but kind code reviewer…"*).
- **Starting prompt** (optional): the first message sent when it starts (*"Review the current changes."*).
- **Connection** and **model** (optional): for example a faster model for simple jobs.
- **Permissions**:
  - **Ask**: asks before every sensitive action;
  - **Auto edits**: edits files without asking;
  - **Read only**: plan mode, it analyzes and proposes without changing anything;
  - **Allow everything**: no confirmation at all. Only for agents you fully trust.
- **Tools allowed without confirmation**: a list such as `Read, Grep, Bash(npm test:*)` to let it run safe commands without asking.
- **Project**: all projects, or only one.

## Claude Code subagents

Claude Code also has *subagents*, defined in `~/.claude/agents/`: Claude can call them on its own during a session. The bottom of the Agents page lists them. You can **export** a Balise agent to this format, or **import** a subagent as a Balise agent.

---
← [[Automations]] · Next: [[Connections and tools|Connections-and-tools]] →

*🇫🇷 [[Version française|Vue-chat]]*

# Chat view

When you click **Start AI**, the session opens as a conversation. Behind it runs the real Claude Code, with your account and settings; Balise only makes it easier to read and to steer.

![Chat view: the AI edits a file and draws a diagram](images/en/chat-top.png)

## Talk to the AI

- Type your request and press **Enter**. **Shift+Enter** adds a new line.
- Type **/** to see Claude Code's commands (for example `/compact`, or your own skills), with autocompletion.
- **Images**: paste one (**Ctrl/⌘+V**) or drop it on the conversation (up to 5 images, 8 MB each). Dropped files that are not images insert their path.
- While the AI works, press **Esc** (or the stop button) to interrupt it.
- On a new session, suggestions help you start: explain the project, find bugs, add a feature, write a README.

## Working modes

The button under the message box sets how much freedom the AI has:

| Mode | What the AI does |
|---|---|
| **Ask before acting** | Asks for your approval before editing a file or running a command. |
| **Edits accepted** | Edits files without asking, but still asks before each command (install, run, delete…). |
| **Plan first** | Studies the project and proposes a plan; nothing changes until you approve it. |

## Approve or refuse an action

When the AI needs your approval, Balise shows what it wants to do, with the exact command or file. You can:

- **Allow** it once;
- **Always allow for this session**: the same kind of action won't be asked again until the session ends;
- **Refuse** it, optionally telling the AI what to do instead.

When the AI **asks you a question**, click an option (or type another answer) and **Answer**. When it **proposes a plan**, read it, then **Approve the plan** or **Keep planning** with your remarks.

If you are in another tab or another app, Balise lets you know that the AI is waiting for you.

## See what changed, and undo it

![Changed files and Undo](images/en/chat-bottom.png)

After each reply that modified files, a summary lists them. Click a file to open it, or **Undo these changes** to put the files back exactly as they were before that reply. The AI is told, so it doesn't build on files that no longer exist.

> Undo covers the files the AI edited with its editing tools. Changes made by commands it ran (for example `npm install`) can't be undone this way: use Git for that.

## Diagrams, code and images

- Code is shown with **syntax highlighting** and a copy button.
- **Mermaid diagrams** are drawn right in the conversation. **Open in preview** shows them larger in the [[preview panel|Preview-and-files]].
- When the AI mentions an image of your project, it appears in the conversation.

## Memory of the conversation

The small gauge next to the mode shows how full the AI's memory (context) is. From 60 %, a **Summarize** button appears: it condenses the conversation to free space without losing the thread. Claude Code also does it automatically when needed.

## Search, resume, terminal

![Conversations page](images/en/conversations.png)

- **Ctrl/⌘+F** searches the conversation.
- **Resume** (top right) reopens a past conversation; all conversations are also listed in the project's **Conversations** tab and on the **Conversations** page.
- The **terminal** button opens the same conversation in a real terminal, if you need Claude Code's full-screen interface.
- Prefer the terminal for every session? **Settings › Terminal and preview › Session display**.

## Tips

- Be specific: *"Add a banner at the top of index.html that says Free delivery over $30"* works better than *"improve the home page"*.
- Ask for a plan first on big changes (**Plan first** mode).
- Use **Edits accepted** when you trust the direction, and check the summary of changed files at the end.

---
← [[Projects and spaces|Projects-and-spaces]] · Next: [[Tasks and timeline|Tasks-and-timeline]] →

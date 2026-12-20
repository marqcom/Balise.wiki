*🇫🇷 [[Version française|Sauvegarde-et-restauration]]*

# Backup and restore

One click saves **everything** into a single `.zip` that you can restore on this computer or another one, even on another system (Windows ⇄ macOS ⇄ Linux).

## Back up everything

**Settings › Data › Back up everything** (or command palette › *Back up everything*).

![Backup window](images/en/backup.png)

Choose what goes in:

- **Project files**: the contents of your project folders.
- **Lightweight version**: without the heavy folders that tools recreate on their own (`node_modules`, `.venv`…). Recommended.
- **Obsidian notes**: your whole vault, if you use one.
- **AI conversations**: each project's session history, so you can resume them later.

Always included: spaces, projects, tasks, timeline, agents, automations and settings. **API keys are never exported**: they stay in your system's keychain.

Keep the `.zip` on an external drive or a cloud folder.

## Restore

**Settings › Data › Restore** (or command palette › *Restore a full backup*), then pick the `.zip`.

- **Put projects back where they were**, when possible on this computer. A folder that still exists is simply linked, without touching it.
- Choose a **folder to recreate the rest** (for example when you move to a new computer).
- **Nothing is overwritten**: files and notes already present are kept. Projects already in Balise are skipped.
- Restored automations are **paused**: turn them back on when you are ready.

Paths are rewritten for the new machine, so a backup made on Windows restores fine on a Mac or on Linux.

## Export or import a few projects

To send one or more projects to someone, or move them alone: command palette › **Export projects**, or right-click a project › **Export…**. On the other side: command palette › **Import a backup**, then choose where to recreate them.

---
← [[Settings]] · Next: [[Keyboard shortcuts|Keyboard-shortcuts]] →

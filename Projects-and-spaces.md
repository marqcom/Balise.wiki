*🇫🇷 [[Version française|Projets-et-espaces]]*

# Projects and spaces

A **project** is a folder on your computer where the AI works. Projects are grouped in **spaces** (for example *Clients*, *Personal*, *Learning*) and can have **sub-projects**.

## Create a project

Click **+ New project** on the home page (or **+** next to *Projects* in the sidebar).

![New project window](images/en/new-project.png)

- **Project name**, and optionally its **space** and a **parent project** (to make it a sub-project).
- **New folder** creates the folder for you; **Existing folder** links a folder you already have.
- A **due date** and a **description** (both optional).
- A **color and icon**, shown everywhere in Balise.
- **Create project notes**: a Markdown note for the goal, decisions and next steps. The AI keeps it up to date.
- **Start the AI right away**: opens a chat session as soon as the project is created.

## The sidebar

- Click a project to open it; drag and drop to reorder projects or move them to another space.
- The **star** marks a pinned project (always first). A small **dot** next to a project means an AI session is open in it.
- Right-click a project for everything else: start the AI, new task, new sub-project, resume the last conversation, pin, move to another space, project settings, open the folder, export, archive or delete.
- **Machines** (bottom of the sidebar) lists this computer and your SSH servers, with their status. Click one to open a terminal on it.

## The project page

![Project page](images/en/overview.png)

At the top, the project's key facts:

- **Folder**: click to open it in your file manager.
- **Git**: the current branch and the number of changes. Click *N changes* to list the modified files; click a file to see its diff.
- **Machines**: the servers linked to this project (the AI knows it can use them).
- **Activity**: last activity, number of conversations, open tasks.

Below:

- **Sub-projects**: one card per sub-project, with its progress. Click a card to open it, or **New sub-project** to split a big project into parts.
- **Project notes**: the full note, easy to read. Links between notes (Obsidian style) become clickable tags that open the linked note. **Edit** to change it.
- **Recent conversations** and **Progress** (task counts and next tasks).

The tabs at the top of the page switch between **Overview**, **[[Tasks|Tasks-and-timeline]]**, **[[Timeline|Tasks-and-timeline]]** and **Conversations**.

## Start the AI

The orange **Start AI** button opens a new session in the [[Chat view|Chat-view]]. The arrow next to it lets you choose a connection, launch an [[agent|Agents]], resume a past conversation, or open a plain terminal (on this computer or on a machine).

## Folders to sort

Balise notices folders where an AI has worked but which are not projects yet. Open them from the command palette (**Ctrl K › Folders to sort**) or **Settings › Data**: for each folder, make it a project, attach it to an existing one, or ignore it.

## Auto-organize

Got many projects in a mess? **Settings › Data › Start auto-organize** opens an AI session that reviews your spaces, projects and notes, proposes a plan, **waits for your approval**, then applies it. It only changes Balise's organization: it never moves or deletes your files.

## Archive or delete

**Archive…** (in the project's menu) frees disk space: the project is compressed into a `.zip` in your archive folder (**Settings › Data**), the archive is checked, then the folder and its conversations go to the **Trash**. Its notes and previews are kept, the project stays in *Archived*, and **Restore** brings it back in one click.

**Delete…** offers three levels:

- **Remove from Balise**: nothing is deleted on disk.
- **Delete history**: conversations, project notes and previews. The project folder is kept.
- **Delete everything**: history and project folder.

Deleted items always go to the **Trash**, never straight to oblivion.

---
← [[Installation]] · Next: [[Chat view|Chat-view]] →

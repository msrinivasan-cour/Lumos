# Lumos Codex Setup Guide

Use this guide before generating a Lumos prototype in Codex.

This file covers only the setup steps: creating the project folder, adding the required Lumos files, opening the folder in Codex, and enabling the Build Web App capability.

---

## 1. Create a local project folder

Create a new folder on your computer for the Lumos prototype.

Example folder name:

```text
kgd-lumos-prototype
```

Use a clear project-specific name so it is easy to find later.

---

## 2. Add the required Lumos files

Inside the project folder, add the following files from the Lumos GitHub repo:

```text
Business_PRD.md
Lumos_PRD_Template.md
Fast_Prototype_Prompt.md
Stakeholder_Ready_Prototype_Prompt.md
```

Your folder should look like this:

```text
kgd-lumos-prototype/
├── Business_PRD.md
├── Lumos_PRD_Template.md
├── Fast_Prototype_Prompt.md
└── Stakeholder_Ready_Prototype_Prompt.md
```

### File purpose

| File | Purpose |
|---|---|
| `Business_PRD.md` | The original business requirement document for the project |
| `Lumos_PRD_Template.md` | The standard Lumos structure used to create a prototype-ready PRD |
| `Fast_Prototype_Prompt.md` | Prompt for a quick, lightweight prototype |
| `Stakeholder_Ready_Prototype_Prompt.md` | Prompt for a more polished stakeholder-review prototype |

---

## 3. Open the folder in Codex

Open Codex and add/open the project folder you created.

Make sure Codex is working inside the folder that contains the Lumos files.

Do not start by pasting the prompt into a blank Codex chat. Codex should first have access to the project folder and the `.md` files inside it.

---

## 4. Enable the Build Web App capability

Before asking Codex to generate the prototype, enable or select the **Build Web App** capability/plugin.

This allows Codex to create a runnable frontend prototype instead of only returning text instructions.

Use this setup only for frontend prototype generation.

---

## 5. Confirm Codex can see the files

Before generating anything, ask Codex:

```text
Can you see the files in this project folder? Please list the Markdown files available.
```

Codex should list files similar to:

```text
Business_PRD.md
Lumos_PRD_Template.md
Fast_Prototype_Prompt.md
Stakeholder_Ready_Prototype_Prompt.md
```

If Codex cannot see the files, reopen the correct folder or move the files into the folder Codex is using.

---

## 6. Setup is complete

Once Codex can see the files and Build Web App is enabled, the project is ready for the Lumos workflow.

Next step: ask Codex to read the Business PRD and Lumos PRD template, identify gaps, and generate the completed `Lumos_PRD.md`.

---

## Quick mental model

```text
Create local folder
↓
Add Lumos Markdown files
↓
Open folder in Codex
↓
Enable Build Web App
↓
Confirm Codex can see the files
↓
Start Lumos workflow
```

---

## Important reminder

Lumos is not a production app setup.

This setup is only for creating a frontend-only clickable prototype with dummy data for early stakeholder validation.

Do not connect real APIs, backend services, databases, authentication, secrets, tokens, or production systems unless explicitly approved.

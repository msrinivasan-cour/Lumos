# Using Lumos on Claude

Lumos is a **framework**, not an app — it's a PRD template plus a master prompt that turns a Business PRD into a reviewable interactive prototype. It's tool-agnostic, so running it on Claude works the same way as running it on Codex or Cursor: you supply the same three inputs, Claude does the analysis and generation.

This guide covers how to run Lumos specifically on Claude, and what's different from the Codex workflow.

---

## What you need before you start

From the [Lumos repo](https://github.com/msrinivasan-cour/Lumos):

1. `Lumos_PRD_Template.md` — the standard prototype spec structure
2. `Lumos_Master_Prompt_High_Quality_Version.md` **or** `Lumos_Master_Prompt_Quick_Version.md` — pick based on how much time/fidelity you want (see below)
3. Your own `Business_PRD.md` — the actual business requirements for what you're prototyping

You do **not** need Codex, Cursor, or any IDE. Everything below happens directly in a Claude chat.

---

## Step 1 — Choose High Quality or Quick

| | High Quality | Quick |
|---|---|---|
| Time | ~20–25 min | ~5–15 min |
| Questions asked | Up to ~10 clarifying questions | Max 3 clarifying questions |
| Output | Full `Lumos_PRD.md` + polished multi-state prototype (loading/empty/success states, full filter set, dual-table structures, etc.) | Lean prototype covering the core workflow only, minimal polish |
| Best for | Stakeholder-ready reviews, complex tools with many requirements | Early gut-checks, "does this direction even make sense" validation |

You can run both back-to-back on the same PRD — Quick first to validate direction, High Quality once you're confident.

---

## Step 2 — Give Claude the three inputs

In a Claude chat, give Claude the GitHub repo link and ask it to pull the template/master prompt files itself (Claude can clone/read public repos), while you paste or upload your own Business PRD separately.

## Step 3 — Run it

Tell Claude:

```
Use Business_PRD.md.
Use Lumos_PRD_Template.md.
Use [Quick or High Quality] Master Prompt.
Generate a Lumos PRD.
Identify missing information.
Ask any critical questions.
Then generate a frontend-only prototype.
```

Claude will:
1. Analyze the Business PRD against the Lumos template
2. Flag requirement gaps
3. Ask you clarifying questions (navigation, filters, exports, permissions, layout — whatever's ambiguous)
4. Generate `Lumos_PRD.md`
5. Build the interactive prototype

## Step 4 — Answer clarification questions

Same as the Codex flow — Claude may ask about things like default filter states, what happens on empty results, or how a metric should be labeled. Answer what you can; for anything you're unsure of, it's fine to say "make a reasonable assumption and flag it" — Claude will note it explicitly rather than silently guessing.

## Step 5 — Review the output

Claude generates:
- `Lumos_PRD.md` — the finalized, gap-filled spec
- The prototype itself, built as a **Claude artifact** (self-contained HTML/React, all mock data generated client-side)

## Step 6 — Deploy (optional)

Since the prototype is a single self-contained Claude artifact, you usually don't need separate hosting:
- Share the `.html` file directly (Slack, email, Drive) — anyone can open it, no setup needed
- Or have reviewers drop the file into their own Claude chat to view/interact with it
- Or use Claude.ai's artifact share link, if enabled on your plan
- Deploy to Vercel/Netlify/internal hosting only if you specifically want a persistent, non-file URL (e.g. `https://project-name.vercel.app`) for recurring stakeholder demos

## Step 7 — Share for stakeholder validation

Same as the standard Lumos flow — send the prototype (file or link) to stakeholders and validate:
- Screens
- Workflows
- Navigation
- Reports / calculations
- Overall UX

before engineering effort is committed.

---

## Tips

- If your Business PRD has placeholder/incomplete sections (e.g. "XXX" milestones, blank success metrics), Claude will flag those as gaps — fill in what you can, or let Claude ask about them.
- For MVPs that update an *existing* dashboard or tool, mention that explicitly — Claude will treat it as additive scope rather than building a v1 from scratch.
- Ask Claude to state its assumptions inline (labels, default filter states, mock data ranges) so reviewers know what's spec-driven vs. interpreted.
- You can iterate: after the first prototype, tell Claude what to change ("make the filters default to excluding Standard segment," "split this into two screens") and it'll update the same artifact.

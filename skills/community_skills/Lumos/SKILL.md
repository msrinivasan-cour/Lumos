---
name: Lumos
description: >
  Prototype-first product validation framework that converts Business PRDs into
  stakeholder-reviewable interactive prototypes before engineering begins. Use
  when a user wants to validate product requirements, generate a Lumos PRD,
  identify requirement gaps, or build a frontend-only clickable prototype from
  a business PRD. Trigger on phrases like "run Lumos", "create a prototype from
  this PRD", "validate requirements before build", or "generate stakeholder
  prototype".
---

# Lumos — Prototype-First Product Validation

## What This Skill Does

Lumos helps teams convert a Business PRD into a stakeholder-reviewable interactive prototype before engineering begins. The workflow improves requirement quality, reduces rework, and accelerates alignment by letting stakeholders validate solutions before development starts.

Core workflow:

```text
Business PRD → Lumos PRD → Interactive Prototype → Stakeholder Validation → Engineering
```

## When To Use

Trigger Lumos when the user wants to:

- Turn a Business PRD into a prototype-ready specification
- Identify gaps or ambiguities in product requirements
- Build a frontend-only clickable prototype for stakeholder review
- Validate workflows, screens, navigation, or calculations before engineering

## Supported Project Types

- Workflow tools (case assist, internal ops, Salesforce extensions)
- Analytics platforms (dashboards, monitoring, intelligence)
- Executive intelligence platforms (ROI predictors, EBRs, value realization)

## Required Inputs

The user should provide:

1. `Business_PRD.md` — the business requirements for the project

Read these files from this skill package:

| File | Purpose |
| --- | --- |
| `Lumos_PRD_Template.md` | Standard prototype specification structure |
| `Lumos_Master_Prompt_High_Quality_Version.md` | Full workflow (~20–25 min, stakeholder-ready) |
| `Lumos_Master_Prompt_Quick_Version.md` | Fast workflow (~5–15 min, directional validation) |

Optional setup references:

| File | Purpose |
| --- | --- |
| `LUMOS_CODEX_SETUP.md` | Codex project setup before running Lumos |
| `Using_Lumos_on_Claude.md` | Claude-specific usage guide |
| `README.md` | Framework overview and success criteria |

## Mode Selection

| Mode | File | Best for |
| --- | --- | --- |
| High quality | `Lumos_Master_Prompt_High_Quality_Version.md` | Stakeholder-ready reviews, complex tools |
| Quick | `Lumos_Master_Prompt_Quick_Version.md` | Early direction checks, fast validation |

Default to High Quality unless the user explicitly asks for speed or a quick prototype.

## Execution Steps

1. Read the user's `Business_PRD.md`.
2. Read `Lumos_PRD_Template.md`.
3. Read the selected master prompt file.
4. Analyze requirements, classify gaps, and ask only critical clarifying questions.
5. Generate `Lumos_PRD.md` using the template (High Quality mode).
6. Build a frontend-only prototype with mock data.
7. Summarize assumptions, open questions, and stakeholder review areas.

## Core Constraints

- Frontend-only prototype — no backend, APIs, databases, or production integrations
- Mock data only — no real customer data
- No authentication unless explicitly required by the PRD
- Assumptions and notes belong in README or chat output, not embedded in the prototype UI
- Apply Coursera design tokens when building Coursera-facing prototypes (see master prompts)

## Outputs

A successful Lumos run produces:

- `Lumos_PRD.md` — gap-filled prototype specification (High Quality mode)
- Interactive frontend prototype — runnable locally or deployable to Vercel/Netlify
- Summary of assumptions, missing information, and suggested stakeholder validation questions

## Success Criteria

Stakeholders should be able to answer:

**"Is this what we want to build?"**

before engineering effort is invested.

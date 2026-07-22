# Lumos

## Prototype-First Product Validation Framework

Lumos is a prototype-first product validation framework that helps teams convert Business PRDs into stakeholder-reviewable interactive prototypes before engineering begins.

The goal of Lumos is to improve requirement quality, reduce rework, and accelerate stakeholder alignment by enabling teams to validate solutions before development starts.

---

# Why Lumos?

Many product requirements only become clear once stakeholders can see and interact with a solution.

Today, projects often follow this process:

Problem Statement
→ Business PRD
→ Engineering Build
→ Stakeholder Feedback
→ Requirement Changes
→ Rework

Lumos introduces a prototype-first workflow:

Problem Statement
→ Business PRD
→ Lumos
→ Interactive Prototype
→ Stakeholder Validation
→ Requirement Refinement
→ Engineering Build

The objective is simple:

**Build the right thing before building the thing right.**

---

# What Lumos Is

Lumos is not a standalone application.

Lumos is a framework that provides:

* A standardized PRD structure
* Requirement gap analysis
* Prototype generation workflow
* Reusable prompts

Lumos can be used with:

* Codex
* Cursor
* Claude Code
* Other AI-assisted development environments

The framework is tool-agnostic.

---

# What Is Included In This Repository

## Lumos_PRD_Template.md

Standard prototype specification template.

Used to convert business requirements into prototype-ready requirements.

---

## Lumos_Master_Prompt.md

Master prompt used to:

* Analyze Business PRDs
* Identify requirement gaps
* Generate Lumos PRDs
* Build frontend prototypes

There are 2 prompts available -
1. The High Quality Version - Run time is 20-25 minutes
2. The Quick Version - Run time is 5-7 minutes

---

# Supported Project Types

Lumos currently supports three primary project archetypes.

## Workflow Tools

Examples:

* Case Assist
* Internal Operations Tools
* Salesforce Extensions

---

## Analytics Platforms

Examples:

* Knowledge Gap Detection
* Monitoring Dashboards
* Intelligence Platforms

---

## Executive Intelligence Platforms

Examples:

* ROI Predictor
* Executive Business Reviews
* Value Realization Tools

---

# How To Use Lumos

## Step 1

Create a Business PRD.

Example:

```text
Business_PRD.md
```

---

## Step 2

Open your project in Codex/Claude/Any AI Tool.

---

## Step 3

Provide:

```text
Business_PRD.md
```

and reference:

```text
Lumos_PRD_Template.md
```

and

```text
Lumos_Master_Prompt.md
```

---

## Step 4

Run Lumos.

Example:

```text
Use Business_PRD.md.

Use Lumos_PRD_Template.md.

Use Lumos_Master_Prompt.md.

Generate a Lumos PRD.

Identify missing information.

Ask any critical questions.

Then generate a frontend-only prototype.
```

---

## Step 5

Answer any clarification questions.

Lumos may ask about:

* Navigation
* Visualizations
* Exports
* Permissions
* Layout decisions

---

## Step 6

Lumos generates:

```text
Lumos_PRD.md
```

and

```text
Interactive Prototype
```

Typical generation time:

~20–25 minutes

---

## Step 7

Deploy the generated frontend.

Recommended options:

* Vercel
* Netlify
* Internal Hosting

Output:

A shareable URL

Example:

```text
https://project-name.vercel.app
```

---

## Step 8

Share the prototype with stakeholders.

Validate:

* Screens
* Workflows
* Navigation
* Reports
* Calculations
* User experience

before engineering begins.

---

# Success Criteria

A successful Lumos project enables stakeholders to answer:

**"Is this what we want to build?"**

before engineering effort is invested.

---

# Core Principle

**Validate the product before building the product.**

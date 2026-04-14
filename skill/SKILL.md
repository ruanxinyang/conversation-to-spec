---
name: conversation-to-spec
description: >
  Turn messy meeting notes, chat logs, and requirement discussions into structured technical documents
  (PRD, tech spec, task breakdown, open questions). Use this skill whenever the user wants to extract
  requirements from conversations, parse meeting notes into specs, create structured documents from
  unstructured discussions, says "conversation to spec", "把会议纪要转成需求", "整理这段讨论",
  "extract requirements", or provides meeting notes/chat logs wanting them organized.
  Also triggers when the user pastes a long block of conversational text and asks to make sense of it.
allowed-tools: "Read, Write, Glob, Grep"
---

# Conversation-to-Spec

Extract structured technical documents from unstructured conversations.

## Language

Instructions are in English. Match output language to user's language.

## Step 1: Accept Input

The user will provide input in one of these ways:

| Method | How to Handle |
|--------|--------------|
| Pasted text | Use directly from the conversation |
| File path (.txt, .md) | Read the file |
| File path (.docx) | Read the file (Claude can handle .docx) |
| Multiple files | Read all, treat as one combined source |

If the user hasn't provided input yet, ask: "Please paste your meeting notes/chat log, or provide the file path."

## Step 2: Extract Raw Information

Parse the input and extract these categories. Keep exact quotes as evidence.

| Category | What to Extract |
|----------|----------------|
| **Requirements** | Features, capabilities, behaviors explicitly requested |
| **Decisions** | Choices that were made during the discussion |
| **Constraints** | Limitations mentioned (budget, timeline, tech stack, team size) |
| **Open Questions** | Things discussed but not resolved |
| **Owners** | Who is responsible for what |
| **Deadlines** | Any dates or timeframes mentioned |
| **Assumptions** | Things implied but not explicitly stated |

## Step 3: Detect Problems

Before generating output, scan for issues:

- **Contradictions:** Person A says "real-time" but Person B says "batch processing is fine" — flag both with quotes
- **Ambiguity:** "It should be fast" — what does "fast" mean? Under 100ms? Under 1s?
- **Missing pieces:** A feature was requested but nobody discussed how it would work
- **Scope creep signals:** Features that expanded significantly during discussion

Present problems to the user ONE AT A TIME. Ask them to clarify before proceeding. Format:

> I found a potential contradiction in the discussion:
> - [Person A]: "We need real-time updates for the dashboard"
> - [Person B]: "Batch processing every 5 minutes is sufficient"
>
> Which approach should the spec reflect?

## Step 4: Choose Output Documents

Ask the user which documents to generate:

1. **PRD (Product Requirements Document)** — what to build and why
2. **Technical Spec** — how to build it
3. **Task Breakdown** — actionable task list with priorities
4. **Open Questions** — unresolved items needing decisions

Default: generate all four. If the user picks specific ones, only generate those.

## Step 5: Generate Documents

Read the corresponding template from `templates/` for each document type. Fill it in based on extracted information.

### Key Rules

- **Quote the source.** When stating a requirement, include where it came from: `(from: "We definitely need SSO" — Sarah, line 47)`. This lets the user verify you extracted correctly.
- **Don't invent requirements.** If nobody discussed error handling, write "Not discussed" — don't add your own ideas for what error handling should look like.
- **Mark confidence levels.** EXPLICIT (directly stated), INFERRED (you deduced it from context), or ASSUMED (your best guess — needs confirmation).
- **Convert relative dates.** "Next Friday" → "2026-04-17 (next Friday)". Relative dates become meaningless after a week.
- **Preserve dissent.** If people disagreed, record both positions. Don't silently pick one.

## Step 6: Save and Present

Save each document as a separate file. Suggest filenames based on the project name extracted from the discussion.

Default location: current working directory, or `docs/` if it exists.

```
[project-name]-prd.md
[project-name]-tech-spec.md
[project-name]-tasks.md
[project-name]-open-questions.md
```

After saving, give the user a brief summary: how many requirements extracted, how many open questions found, any major risks identified.

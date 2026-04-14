# Conversation-to-Spec

> Turn messy meeting notes into structured technical specs.
>
> 会议纪要/聊天记录 → 结构化需求文档

A Claude Code skill that extracts structured technical documents (PRD, tech spec, task breakdown, open questions) from unstructured meeting notes, chat logs, and requirement discussions.

## Features

- **Multi-format Input** - paste text directly or provide file paths (.txt, .md, .docx)
- **4 Output Documents** - PRD, Technical Spec, Task Breakdown, Open Questions
- **Contradiction Detection** - flags conflicting statements from different participants
- **Source Tracing** - every requirement links back to the exact quote from the discussion
- **Confidence Marking** - EXPLICIT / INFERRED / ASSUMED labels on every item
- **Multilingual** - responds in your language

## Installation

### Method 1: Install .skill file (Recommended)

Download `conversation-to-spec.skill` from this repo, then run in Claude Code:

```
/install-skill /path/to/conversation-to-spec.skill
```

### Method 2: Manual install

```bash
# Project-level
cp -r skill/ .claude/skills/conversation-to-spec/

# Global
cp -r skill/ ~/.claude/skills/conversation-to-spec/
```

## Usage

| Trigger | Description |
|---------|-------------|
| "Turn these meeting notes into a spec" | Paste notes + generate docs |
| "Extract requirements from `notes.md`" | Read file + generate docs |
| "把会议纪要转成需求" | Chinese trigger |
| "整理这段讨论" | Organize discussion |
| "Parse these notes into tasks" | Task breakdown focus |

## Workflow

1. Provide input (paste text or file path)
2. Skill extracts requirements, decisions, constraints, open questions
3. Contradictions and ambiguities are flagged one-by-one for your clarification
4. Choose which documents to generate (default: all 4)
5. Documents saved as separate files

## Output Documents

| Document | What It Contains |
|----------|-----------------|
| **PRD** | User stories, functional/non-functional requirements, priorities |
| **Tech Spec** | Architecture, API design, data model, dependencies |
| **Task Breakdown** | Prioritized task table with owners, dependencies, estimates |
| **Open Questions** | Unresolved items, contradictions, assumptions needing confirmation |

## File Structure

```
skill/
├── SKILL.md                              # Main skill instructions
└── templates/
    ├── prd-template.md                   # PRD template
    ├── tech-spec-template.md             # Technical spec template
    ├── task-breakdown-template.md        # Task breakdown template
    └── open-questions-template.md        # Open questions template
```

## License

MIT

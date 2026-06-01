---
name: btec-uzbek-assignment
description: Write Pearson BTEC-style assignments in natural Latin Uzbek with LO/P/M/D mapping, Harvard referencing, Pandoc-friendly markdown, image/table numbering, and reusable report scaffolds. Use when the user mentions BTEC, Pearson, assignment briefs, learning outcomes, pass merit distinction criteria, Uzbek academic writing, or Pandoc export.
disable-model-invocation: true
---

# BTEC Uzbek Assignment

## Purpose
Use this skill for assignment writing workflows where:

- the brief is in PDF or markdown
- the output must be in Latin Uzbek
- structure is driven by `LO`, `P`, `M`, `D`
- the user wants markdown first, then Pandoc export

## Core rules

1. Communicate with the user in English unless asked otherwise.
2. Write assignment content in natural Latin Uzbek.
3. Keep technical keywords in English when translation sounds unnatural, for example: `disruptive innovation`, `business model`, `blockchain`, `IoT`, `AI`, `KPI`, `ROI`, `OKR`, `MVP`.
4. Avoid robotic or over-literary Uzbek.
5. Prefer short and medium sentences over long stacked ones.
6. Use markdown as source of truth.
7. Map every section to the rubric explicitly.

## Required workflow

### 1. Extract brief
Create `brief.md` with:

- qualification / unit
- assignment title
- scenario / case company
- required output
- formatting rules
- word count
- deadline
- all `LO`, `P`, `M`, `D` criteria
- source list from the brief

### 2. Build outline
Default structure:

1. Executive Summary
2. Kirish
3. LO1
4. LO2
5. D1
6. LO3
7. LO4
8. D2
9. Xulosa va tavsiyalar
10. Foydalanilgan adabiyotlar
11. Ilovalar

### 3. Write section by section
For each section:

- satisfy named criteria directly
- keep the AgroNova-style case or current case visible
- include tables where comparison helps
- include image placeholders and prompts when visuals are planned
- keep citation placeholders only when the exact source is not yet confirmed

### 4. Finalize
Before export:

- verify all `P`, `M`, `D` criteria are covered
- verify image and table numbering
- verify Harvard formatting
- verify heading hierarchy
- verify Pandoc compatibility

## Tone rules

Good style:

- clear
- modern
- professional
- human
- evidence-led

Avoid:

- ornate openings
- empty claims like `bu juda muhim`
- direct machine-translation phrasing
- unexplained jargon chains

## Numbering rules

Use section-prefixed numbering.

| Section | Figure prefix | Table prefix |
|---|---|---|
| Kirish | `K.x` | `K.x` |
| LO1 | `1.x` | `1.x` |
| LO2 | `2.x` | `2.x` |
| D1 | `D1.x` | `D1.x` |
| LO3 | `3.x` | `3.x` |
| LO4 | `4.x` | `4.x` |
| D2 | `D2.x` | `D2.x` |
| Xulosa | `X.x` | `X.x` |
| Appendices | `A.x` ... | `A.x` ... |

Caption placement:

- figures: below
- tables: above

## Markdown conventions

- Use YAML frontmatter.
- Do not skip heading levels.
- Keep references in a dedicated section.
- Keep large calculations or matrices in appendices.
- Prefer flat markdown tables.

## File scaffold

Use:

```text
Assignments/<Unit Name>/
├── English/
├── Uzbek/
│   ├── brief.md
│   ├── outline.md
│   ├── draft.md
│   ├── references.md
│   └── img/
└── _export/
    └── pandoc-defaults.yaml
```

## Harvard quick rules

- books: `Author, A. (Year) Title. Edition. Place: Publisher.`
- journals: `Author, A. (Year) 'Article title', Journal, volume(issue), pp. xx-yy. doi: ...`
- web: `Organisation (Year) Title. Available at: URL (Accessed: Day Month Year).`
- law / regulation: use institution, identifier, year, then title

Full patterns: [reference.md](reference.md)

## Visual workflow

- Decide visuals by section, not at the end.
- For every image include: ID, type, description, prompt.
- Use English prompts for image generation.
- Keep one consistent visual style across the document.

Prompt boilerplate: [prompts/nano-banana-boilerplate.md](prompts/nano-banana-boilerplate.md)

## Reusable templates

- [templates/brief.md](templates/brief.md)
- [templates/outline.md](templates/outline.md)
- [templates/draft-frontmatter.md](templates/draft-frontmatter.md)
- [templates/pandoc-defaults.yaml](templates/pandoc-defaults.yaml)

## Quality checklist

- [ ] Brief extracted fully
- [ ] Outline maps all criteria
- [ ] Each LO section names its covered criteria
- [ ] D sections synthesize the linked LOs
- [ ] Figures numbered correctly
- [ ] Tables numbered correctly
- [ ] Harvard references checked
- [ ] Uzbek tone sounds natural
- [ ] Markdown exports cleanly with Pandoc

## Examples

See [examples.md](examples.md) for tone, structure, and numbering samples.

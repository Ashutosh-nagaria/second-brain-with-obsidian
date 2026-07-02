# Second Brain Vault Documentation

## 1. Project Structure

This vault is organized into two main directories:

- **raw/** — Unprocessed source material. Contains meeting transcripts, notes from various sources, and original documents as captured. Think of this as your inbox—the first place material lands before refinement.
- **wiki/** — Curated, interconnected notes. This is where ideas, decisions, tasks, and lessons are synthesized into permanent knowledge.

Within **raw/**, use:
- **raw/transcripts/** — Meeting recordings, transcripts, and original notes. Link each transcript to the wiki pages you extract from it (e.g., "transcript-2026-07-02-standup" → links to [[task-x]], [[decision-y]]). This traces decisions and tasks back to their source.

Within **wiki/**, folders are organized by domain:
- **decisions/** — Major decisions made, context behind them, and outcomes. Use this to trace how choices evolved.
- **tasks/** — Work items, action items, and commitments. Log who asked for what, what you committed to, and status.
- **lessons/** — Technical lessons learned, organizational insights, and work politics observations.
- **tech/** — Technical concepts, systems, and learning. Reference material you want to understand deeper.
- **people/** — Notes on colleagues, stakeholders, and working relationships.
- **projects/** — Project-specific information, including sprints, demos, and status.
- **reviews/** — Weekly or sprint summaries for manager updates. Template: date, what you shipped, decisions made, lessons from the week. Pulling together a weekly update is then just copying your own notes.
- **templates/** — Reusable stubs to reduce friction when transcribing notes:
  - **task-template.md** — title, asked by, deadline, status, notes
  - **decision-template.md** — what, why, who decided, date, outcome (add outcome later)
  - **lesson-template.md** — what happened, why it matters, how you'll use it

Every folder has:
- **index.md** — Overview of the folder's contents and navigation.
- **log.md** — Chronological log of updates and decisions within that folder.

## 2. Page Conventions

Every wiki page must include YAML frontmatter at the top:

```yaml
---
title: Page Title
type: [concept | entity | source-summary | comparison | project | person]
sources: [List sources, links, or meeting dates]
related: [Links to related pages: [[page-name]]]
created: YYYY-MM-DD
last-updated: YYYY-MM-DD
---
```

**Writing standards:**
- Use [[wiki-links]] to connect ideas. Link liberally between decisions, lessons, people, and tasks.
- Keep pages atomic—one main idea per page. A decision, a lesson, a person, a technical concept.
- Use consistent heading structure: H1 for title, H2 for major sections, H3 for subsections.
- Prefer bullet points for clarity and scannability.

## 3. Style Guide

- **Clear, concise prose.** Avoid jargon where possible. If you must use specialized terms, define them inline.
- **Bullet points over paragraphs** for lists, decisions, and action items. Easier to scan and reference later.
- **Attribute every claim.** Note the source: e.g., "Per Jane's comment in standup on 2026-07-02" or "From the Q3 planning meeting." This matters when you summarize for your manager.
- **Note contradictions explicitly.** If you've heard different things about the same topic, say so: "Engineering thought this would take 2 weeks (sprint planning), but design flagged concerns in the demo."
- **Date entries where it matters.** Especially for decisions, action items, and lessons—you want to know when things happened.
- **Tag action items for easy lookup.** Use simple tags inline:
  - `[assigned-to-me]` — Tasks you committed to.
  - `[assigned-to-jane]` (or other names) — Tasks assigned to someone else; useful for tracking who's responsible.
  - `[blocked]` — Items waiting on something else.
  - `[done]` — Completed tasks. Keeps them visible but marked.
  This lets you grep your notes later to find all your commitments, blockers, or finished work.

## 4. Domain Context

Your vault captures work life: meetings, standups, features, demos, and sprints. You're building a log of decisions made, tasks that came your way, and lessons learned—both technical and organizational. This is your record to summarize for your manager what you did each week, but also a place to learn tech concepts, understand how decisions got made, and observe work politics and organizational dynamics. Every transcript, note, and action item feeds into this: decisions clarify your thinking, tasks track your commitments, lessons help you get smarter over time.

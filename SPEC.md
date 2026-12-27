# Project: SDD vs BMAD (interactive side-by-side explainer)

A single-page interactive explainer that runs the same small feature request through two AI-assisted development approaches, side by side: **Specification-Driven Development (SDD)**, where the developer authors the spec and the AI assists, and **BMAD** (Breakthrough Method of Agile AI Driven Development), where a cast of specialised agents produces the artifacts and the developer directs. Step through both and see who does the thinking, what gets written down, and what each approach costs. Aimed at developers and team leads choosing how to work with AI, and good enough to share.

## How to use this file

1. Create an empty folder, for example `sdd-vs-bmad`, and run `git init` inside it.
2. Save this file in that folder as `SPEC.md`.
3. Open a terminal in the folder, run `claude`, and paste the kick-off prompt below.

## Kick-off prompt (paste into Claude Code)

```
Read SPEC.md in full. It is the source of truth for this project.

Before writing any code, switch to plan mode and:
1. Read the source article linked in the spec, plus the current BMAD
   documentation, and summarise in docs/RESEARCH.md what each approach
   actually says, with links. Do not rely on memory: BMAD changes between
   versions, so note the version checked.
2. Ask me up to 5 clarifying questions about anything ambiguous in the
   spec, including the "Decisions to make" section.
3. Draft both scripted walkthroughs (every step's text, artifact and
   who-does-what) as data in docs/TRACE-DRAFT.md so I can review the story
   before any UI is built.
4. Propose an implementation plan as numbered phases and write it to
   docs/PLAN.md. Wait for my approval.

Rules for the whole project:
- Do not add features that are not in SPEC.md. Suggest additions and wait
  for my agreement.
- Stay fair to both approaches. No winner is declared; the page helps
  people choose. Every claim about either approach must trace back to a
  source listed in docs/RESEARCH.md.
- After each phase: run the build, then stop and summarise what changed.
- Keep a running log of key decisions in docs/DECISIONS.md.
```

---

## SPEC

### Problem

Teams adopting AI for development hear two sets of advice. One says to write the specification yourself and keep the AI on a short lead. The other says to hand the work to a team of specialised agents and approve their output. Both reject unstructured prompting ("vibe coding"), and both want human intent written down before code is generated, so they sound similar. They are not: they differ in who writes the intent, where it lives, and who understands the system afterwards. That is hard to see from a comparison table and easy to see in a worked example.

### Where the idea came from

The SpecPilot article [SDD vs BMAD](https://specpilot.dev/blog/sdd-vs-bmad-methodology-comparison/) lays out the contrast well in words and a table. This project turns it into something you can step through. It also builds on our own [spec-driven development guide](completed/04-spec-driven-development-guide.md) and on [How an Agent Thinks](03-how-an-agent-thinks.md), which uses the same step-through pattern.

> **Source caveat:** the article is written by a vendor of spec-driven tooling, so its description of BMAD is an interpretation. BMAD details in it were checked against version 7.2.1. The page must say so, and the research step must check BMAD's own documentation.

### Audience and tone

Developers and team leads deciding how their team should work with AI, then curious colleagues. Plain English, short sentences, no hype and no cheerleading for either side. Each technical term has a hover/tap definition.

### The core idea

| | SDD | BMAD |
|---|---|---|
| **Developer's role** | Primary author, co-writing with the AI | Director who sets objectives and approves outputs |
| **The spec is…** | A persistent guardrail, versioned in the repo with the code | The output of a facilitated, agent-driven process |
| **Thinking is done by…** | The developer, with AI assisting | Named agents: Analyst, Product Manager, Product Owner, UX, Architect, Developer, plus a Chief of Staff that routes work |
| **Planning coverage** | Depends on what the developer writes | Broad and systematic, even in unfamiliar territory |
| **Typical risk** | Gaps where the developer didn't think of something | Scope expansion, extra complexity, longer timelines, slower reviews |
| **When an incident hits** | The developer traces it through their own knowledge of the spec | Agent-written artifacts may be harder to read under pressure |
| **Token cost** | Lower | Multi-agent mode uses roughly three times as many tokens (per the article) |

The page shows this contrast through the scenario below. The table appears at the end as a summary, not at the start as the answer.

### The scenario (scripted, no live AI calls)

A small fictional team gets this request: *"Add a 'save for later' list to our shopping basket, so shoppers can move items out of the basket and bring them back."* It is small enough to follow in a few minutes, and real enough to need requirements, a design choice and a few edge cases.

Both walkthroughs end with the same feature, and each takes the path its approach implies.

**SDD walkthrough (developer-led):**

1. **Developer writes the intent.** A short requirements section is committed to the repo.
2. **AI interviews the developer.** It asks structured questions: what happens to a saved item whose price changes? Is the list kept after sign-out?
3. **Developer decides and records.** Answers become requirements and acceptance criteria.
4. **Developer sets the design and quality rules.** Architecture notes, security and quality criteria go into the spec, versioned with the code.
5. **AI builds in small steps.** The developer guides it, one step at a time, against the spec.
6. **Developer reviews and commits.** The spec is updated first whenever the plan changes.
7. **Later: an incident.** A saved item shows the wrong price. The developer traces it straight through the spec to the rule that was missed.

**BMAD walkthrough (agent-led):**

1. **Developer states the objective.** One sentence.
2. **Analyst (Mary)** explores the problem and surfaces questions the developer hadn't asked.
3. **Product Manager (John)** writes a PRD. **Product Owner (Sofia)** breaks it into epics and tickets.
4. **UX (Sally)** proposes the interaction. **Architect (Winston)** writes the architecture document.
5. **The Chief of Staff** routes work between agents. The developer approves each artifact.
6. **Developer agent (Amelia)** builds, ticket by ticket.
7. **Verify, learn and adjust.** Agents check the work and feed what they learned back into the plan.
8. **Later: an incident.** The same wrong price. The developer reads agent-written artifacts to find the cause, and it takes longer because they didn't write them.

The two walkthroughs must contain the same hidden trap, such as the price change on a saved item. In SDD the developer thinks of it because the AI interviewed them. In BMAD an agent thinks of it. In each case the page shows how the decision was reached and who now holds the knowledge.

### Layout

Two columns (stacked on mobile), one per approach, always at the same step so you can compare like with like:

1. **Cast:** who is acting at this step (the developer, the AI, or a named agent), shown as avatars with the current actor highlighted.
2. **Artifact:** the document or code produced at this step (requirement, PRD, architecture note, ticket, diff), shown in a readable preview.
3. **Understanding meter:** a bar showing how much of the design reasoning is held by the human, and how much by the agents, as the steps progress. Hover for the breakdown.
4. **Cost strip:** a running count of steps, artifacts produced and relative token use. All figures are illustrative and labelled as such.

Above the columns, a **phase strip** (Clarify → Plan → Build and verify → Learn and adjust) highlights where each approach is. The article notes these are not a fixed sequence, so the strip allows going back.

### Controls

- Step forward / back, Play / Pause, speed control, and a progress scrubber.
- Keyboard shortcuts (arrow keys, space).
- **Sync toggle:** step both columns together, or each on its own.
- **"What if?" toggles** at two points:
  - "What if the incident happens at 2am?" Shows the time it takes to find the cause in each approach.
  - "What if the change is only a typo fix?" Shows BMAD 7's shortcut: changes of about 100 lines or fewer go straight to code, larger ones pause for plan approval, and typo fixes can skip BMAD entirely.
- **"Which fits my team?"**: five questions (how well do you know the technical area, how big is the system, how much control do you want, how many people, how often do incidents occur) that point to an approach and explain why. It never picks a winner for everyone, and shows its reasoning.

### Extra sections below the explainer

- **The summary table** above, with a source for every cell.
- **"What both agree on":** write intent down before generating code; humans approve; the spec is a first-class engineering artifact, whichever approach you use. This is the article's core advice.
- **"Where each can go wrong":** thin specs on one side, scope creep on the other.
- **"They can be combined":** a short, clearly labelled opinion (not from the article) on using BMAD-style discovery for unfamiliar areas and SDD-style ownership for what you maintain.
- **Sources and caveats:** the article, the BMAD docs, the version checked, and the vendor caveat.
- A short glossary.

### Design direction

- Clean, editorial and diagrammatic, like a high-quality interactive article. The two columns get equal visual weight: neither is the hero.
- Consistent colour coding: one colour for the human, one for the AI assisting, one for each agent role family, one for artifacts. Colour is never the only signal.
- Smooth but restrained motion; respects `prefers-reduced-motion`.
- Light and dark mode.
- Accessible: everything reachable by keyboard, step changes announced to screen readers, previews readable at mobile widths with horizontal scrolling inside the block.

### Tech

- Vite + TypeScript (React optional, choose and justify in DECISIONS.md).
- Both walkthroughs live in one typed data file (e.g. `src/walkthroughs.ts`) so steps can be edited without touching UI code. Every step carries a `source` field linking to the claim it illustrates.
- All numbers (steps, artifacts, token use) are computed from the data, never hand-typed.
- No external API calls; it must work offline once loaded.
- Deployed to GitHub Pages using GitHub Actions.

### Decisions to make (ask me during planning)

- Whether to name the BMAD agents (Mary, John, Sofia and so on) or use role names only, given that names may change between BMAD versions.
- Whether the "Which fits my team?" quiz is in the first version or a stretch goal.
- Whether the token and time figures are shown as numbers or as relative bars, given they are illustrative only.

### Acceptance criteria

- A first-time visitor can step through both walkthroughs in under 5 minutes and say who held the design knowledge in each at the end.
- Both walkthroughs reach the same feature and meet the same acceptance criteria, and the hidden trap is caught in both.
- Every claim about either approach links to a source, verified by an automated test over the data file.
- The phase strip always highlights the correct phase for the current step in each column.
- The understanding meter and cost strip are computed from the data and add up.
- Both "What if?" branches can be entered and exited without losing your place.
- The page names the vendor caveat and the BMAD version checked.
- The page never declares an overall winner.
- Works on a phone in portrait orientation.
- Lighthouse accessibility score of 95 or above.

### Out of scope

Live AI calls, running either method for real, user-supplied tasks, accounts, benchmarks that claim measured results, and a full BMAD tutorial. (A "bring your own scenario" mode could be a later stretch goal.)

### README must include

A one-paragraph pitch, a GIF stepping through both columns, the live link, who it's for, the sources and the vendor caveat, how to edit the walkthroughs, and a "How this was built with Claude Code" section.

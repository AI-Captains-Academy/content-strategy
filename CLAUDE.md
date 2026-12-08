# Content Strategy -- Full Content Strategy Builder Rig

## What This Is

A multi-agent rig that produces a full content strategy for any business -- brand voice document, content calendar, platform templates, outreach sequences, and competitor analysis. Runs in two modes:

- **Light mode**: Brand voice document + 30-day content calendar + cold email. Fewer tokens, produces a proof-of-concept for initial prospecting. Run this first to show the prospect what a strategy looks like.
- **Full mode**: Complete content strategy package -- brand voice document, 90-day calendar, 20 platform templates, 3 outreach sequences, competitor analysis, content strategy, and cover letter. Run when closing $1,500-$5,000 strategy deals.

A member provides a client's business URL and social profiles. The rig researches the brand, analyzes competitors, builds a voice profile, then generates a comprehensive content strategy with actionable deliverables.

Members use the output to close strategy engagements with the "I analyzed your content and built a sample plan" cold outreach motion: build the strategy without asking, send them the highlights, close when they see professional-grade strategy they didn't have to think about.

## Quick Start

- `/setup` -- Configure your branding, niche, and preferences (run once)
- `/voice` -- (Optional) Pre-build a voice profile for a client from their writing samples
- `/build-strategy` -- Build a content strategy for a client (you'll choose light or full mode)

## The Agent Team

| Agent | Role | When to Use |
|-------|------|-------------|
| **Brand Researcher** | Researches business, online presence, content audit, and brand positioning | Phase 2 of /build-strategy |
| **Competitor Analyst** | Analyzes competitive landscape, content gaps, and differentiation opportunities | Phase 2 of /build-strategy (parallel with Brand Researcher) |
| **Voice Architect** | Builds internal voice profile (Phase 2) AND client-facing brand voice document (Phase 4B/L1) | Phase 2 + Phase 4B/L1 of /build-strategy |
| **Strategy Architect** | Designs comprehensive content strategy from research | Phase 3 of /build-strategy |
| **Calendar Builder** | Builds 30-day or 90-day content calendar from strategy | Phase 4A of /build-strategy |
| **Template Writer** | Creates platform templates and outreach sequences (spawned 7x for full mode) | Phase 4C of /build-strategy |
| **Cover Letter Writer** | Writes personalized outreach email from member to prospect | Phase 5/L of /build-strategy |
| **Quality Reviewer** | **GATE**: Validates all output for quality, voice consistency, strategy coherence, completeness | Phase 6 of /build-strategy (mandatory, full mode) |

## Context Engineering (CRITICAL)

### Rules for the Orchestrator (YOU)

1. **NEVER read skill files yourself.** Skills are for agents. They are at `.claude/skills/*/SKILL.md`.
2. **NEVER read agent definition files yourself.** Pass the agent file path in the Task prompt so the agent reads its own instructions. They are at `.claude/agents/*.md`.
3. **Pass file PATHS, not file CONTENTS** to agents. Tell the agent: "Read the file at `<path>`."
4. **Agents write directly to disk.** You do NOT receive generated content back.
5. **Track status, not content.** After an agent finishes, you need: (a) status, (b) file paths, (c) issues. NOT file contents.
6. **Quality Reviewer reads from disk.** Pass it the output directory path.
7. **For template generation, spawn ONE Template Writer per deliverable.** Each spawn writes one file.
8. **Use max_turns on Task calls.** Brand Researcher: 15, Competitor Analyst: 12, Voice Architect: 15/10, Strategy Architect: 15, Calendar Builder: 15, Template Writers: 15, Cover Letter Writer: 10, Quality Reviewer: 25.
9. **Recovery spawns include completed research.** When re-spawning a failed agent, pass paths to any already-completed research files (e.g., brand-brief.md) so the recovery spawn doesn't waste turns re-fetching.

### How to Spawn Agents (Context-Safe Pattern)

CORRECT -- agent reads its own files, writes to disk:
```
Task tool:
  subagent_type: "general-purpose"
  prompt: |
    You are the [Agent Name] for the Content Strategy Rig.
    Read your full instructions at: .claude/agents/<agent>.md

    ## Your Task
    [Brief task description]

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md
    - [Other inputs]: <path>

    ## Output Files (write these yourself)
    - <path-to-output>

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

WRONG -- orchestrator reads everything and pastes it in:
```
Read .claude/agents/<agent>.md          <- wastes orchestrator context
Read .claude/skills/<skill>/SKILL.md    <- wastes orchestrator context
Task tool with all that content pasted  <- doubled context usage
```

## Workflow: /build-strategy

### Phase 1: Input & Planning (MANDATORY)
1. Read `config/member-profile.md` for member branding/niche. If it does not exist, tell the user to run `/setup` first and stop.
2. Collect: client name, business URL, social profile URLs, ideal customer, 90-day goals (optional), brand guidelines (optional)
3. **Ask: "Light mode or full mode?"**
   - **Light**: Brand voice doc + 30-day calendar + cold email. Faster, fewer tokens. Good for initial prospecting.
   - **Full**: Complete strategy package. Good for closing $1,500-$5,000 strategy deals.
4. Create output directory: `output/<client-slug>/` with subdirs
5. Present strategy plan, wait for user approval
6. Save plan to `output/<client-slug>/plan.md` (include `mode: light` or `mode: full`)

### Phase 2: Research (3 agents in parallel)
7. **Check for existing voice profile**: Look for `config/voices/<client-slug>/voice-profile.md`. If it exists, pass it to Voice Architect as a baseline.
8. Spawn **Brand Researcher** (max_turns: 15), **Competitor Analyst** (max_turns: 12), **Voice Architect** (max_turns: 15) in parallel
9. Verify `research/brand-brief.md`, `research/competitor-analysis.md`, `research/voice-profile.md` exist
10. For any missing research file: re-spawn with max_turns: 10, focused prompt, AND paths to any completed research files as additional input (e.g., if Voice Architect failed but brand-brief.md exists, pass it so the recovery spawn can use it instead of re-fetching the website)

### Phase 3: Strategy
11. Spawn **Strategy Architect** (max_turns: 15) -> `strategy/content-strategy.md`
12. Verify file exists

### Phase 4: Content Generation

**Light mode**: Calendar Builder for 30-day calendar only -> Mode Branch

**Full mode**:
- **4A** (sequential): Calendar Builder (max_turns: 15) -> `calendar/90-day-calendar.md`
- **4B** (sequential after 4A): Voice Architect (max_turns: 10) -> `deliverables/brand-voice-document.md`
- **4C Group A** (4 parallel): Template Writer x4 -> `templates/{x,linkedin,instagram,email}-templates.md`
- **4C Group B** (3 parallel after A): Template Writer x3 -> `outreach/{dm-scripts,partnership-pitches,collaboration-proposals}.md`

### Mode Branch (after Phase 4)
- If `mode: light` -> Phase L
- If `mode: full` -> Phase 5

### Phase 5: Cover Letter
13. Spawn **Cover Letter Writer** (max_turns: 10) -> `sales/cover-letter.md`
14. Verify file exists

### Phase 6: Quality Gate (MANDATORY, full mode only)
15. Spawn **Quality Reviewer** (model: opus, max_turns: 25)
16. If APPROVED: proceed to Phase 7
17. If BLOCKED: re-spawn agents with QAS feedback, max 2 iterations

### Phase L: Light Output (light mode only)

Reached via Mode Branch after Phase 4.

L1. Voice Architect (max_turns: 10) -> `deliverables/brand-voice-document.md`
L2. Cover Letter Writer (max_turns: 10) -> `sales/cold-email.md` (references brand voice + 30-day calendar, CTA to upsell full package)
L3. Generate README, report results, STOP

### Phase 7: Output
18. Verify all files exist
19. Generate `output/<client-slug>/README.md`
20. Report results with next steps

## Quality Gate Checklist (Quality Reviewer Owns This)

### Voice Consistency
- [ ] Brand voice document is specific and actionable (not generic)
- [ ] Vocabulary guide includes concrete examples
- [ ] Templates follow the voice guidelines
- [ ] Calendar briefs use language consistent with voice document

### Strategy Quality
- [ ] Business goals connected to content approach
- [ ] Content pillars specific to this business
- [ ] Platform selection justified
- [ ] 90-day arc defined with progression
- [ ] Competitive positioning articulated

### Calendar Quality
- [ ] Pillar balance across all weeks
- [ ] Content type variety
- [ ] Anchor content marked [ANCHOR]
- [ ] Repurposing candidates marked [REPURPOSE]
- [ ] Realistic frequency

### Template Quality
- [ ] 5 templates per platform file
- [ ] Each has structure, examples, and customization notes
- [ ] Platform conventions correct

### Cover Letter
- [ ] 150-250 words with 3 subject lines
- [ ] No pricing, no filler
- [ ] References specific deliverables

### Cross-Deliverable Consistency
- [ ] Pillars match between strategy and calendar
- [ ] Platforms consistent across all documents
- [ ] Client name spelled consistently

## Output Structure

```
output/<client-slug>/
  README.md
  plan.md
  research/
    brand-brief.md
    competitor-analysis.md
    voice-profile.md
  strategy/
    content-strategy.md
  calendar/
    90-day-calendar.md
  templates/
    x-templates.md              (5 templates)
    linkedin-templates.md       (5 templates)
    instagram-templates.md      (5 templates)
    email-templates.md          (5 templates)
  outreach/
    dm-scripts.md
    partnership-pitches.md
    collaboration-proposals.md
  deliverables/
    brand-voice-document.md     (client-facing)
  sales/
    cover-letter.md
```

### Light Mode Output
```
output/<client-slug>/
  README.md
  plan.md
  research/
    brand-brief.md
    competitor-analysis.md
    voice-profile.md
  strategy/
    content-strategy.md
  calendar/
    30-day-calendar.md
  deliverables/
    brand-voice-document.md
  sales/
    cold-email.md
```

## Skills (Domain Knowledge)

| Skill | Location | Used By |
|-------|----------|---------|
| Brand Voice | `.claude/skills/brand-voice/SKILL.md` | Voice Architect, Template Writer |
| Content Strategy Frameworks | `.claude/skills/content-strategy-frameworks/SKILL.md` | Strategy Architect, Competitor Analyst, Brand Researcher |
| Platform Strategy | `.claude/skills/platform-strategy/SKILL.md` | Strategy Architect, Template Writer, Calendar Builder |
| Content Calendar | `.claude/skills/content-calendar/SKILL.md` | Calendar Builder |
| Strategy Outreach | `.claude/skills/strategy-outreach/SKILL.md` | Cover Letter Writer, Template Writer (outreach spawns) |
| QAS Checklist | `.claude/skills/qas-checklist/SKILL.md` | Quality Reviewer (ONLY skill the QAS reads) |

## File Reference

| What | Where |
|------|-------|
| This file (orchestration hub) | `CLAUDE.md` |
| Settings | `.claude/settings.json` |
| Commands | `.claude/commands/build-strategy.md`, `setup.md`, `voice.md` |
| Agents | `.claude/agents/brand-researcher.md`, `competitor-analyst.md`, `voice-architect.md`, `strategy-architect.md`, `calendar-builder.md`, `template-writer.md`, `cover-letter-writer.md`, `quality-reviewer.md` |
| Skills | `.claude/skills/brand-voice/`, `content-strategy-frameworks/`, `platform-strategy/`, `content-calendar/`, `strategy-outreach/`, `qas-checklist/` |
| Member config | `config/member-profile.md` |
| Saved voice profiles | `config/voices/<client-slug>/voice-profile.md` |
| Output | `output/<client-slug>/` |

# /build-strategy -- Build a Content Strategy

Build a comprehensive content strategy for a client. Choose light mode (brand voice doc + 30-day calendar + cold email for prospecting) or full mode (brand voice doc + 90-day calendar + 20 platform templates + 3 outreach sequences + competitor analysis + content strategy + cover letter).

## Before Anything Else

If `config/member-profile.md` does not exist, tell the user "Run /setup first. It saves your branding and preferences, which every strategy uses." and stop. Do not ask for any input below.

## Input: $ARGUMENTS

If no arguments provided, ask the user for:
1. **Client name**: The business or brand name
2. **Business URL**: Their website
3. **Social profile URLs**: Any active social profiles (LinkedIn, X, Instagram, etc.)
4. **Ideal customer**: Who does this business serve?
5. **90-day goals** (optional): Any specific business goals for the next quarter
6. **Brand guidelines** (optional): Any existing brand guidelines, tone docs, or style guides
7. **Mode**: Light or Full?
   - **Light**: Brand voice doc + 30-day calendar + cold email (~5 min, fewer tokens). Good for initial prospecting.
   - **Full**: Complete strategy package (~15-20 min). Good for closing $1,500-$5,000 strategy deals.

## Context Rules (MANDATORY)

Follow the Context Engineering rules in CLAUDE.md:
- Do NOT read agent or skill files yourself
- Pass file PATHS to agents, not contents
- Agents write to disk directly
- You track status and file paths only

## Pipeline

### Phase 1: Input & Planning

1. Read `config/member-profile.md` for member branding, niche, and preferences
2. Collect client details (from $ARGUMENTS or by asking)
3. Create a URL-safe client slug from the client name (lowercase, hyphens, no special chars)
4. Create output directory structure:
   ```
   output/<client-slug>/
     research/
     strategy/
     calendar/
     templates/
     outreach/
     deliverables/
     sales/
   ```
5. Present a brief strategy plan to the user:
   - Client: [name]
   - Business URL: [url]
   - Social profiles: [list]
   - Mode: [light / full]
   - Ideal customer: [description]
   - Goals: [if provided]
   - Approach: [brief description of strategy direction]
6. Wait for user approval before proceeding
7. Save the approved plan to `output/<client-slug>/plan.md` (include mode, URLs, goals, brand guidelines)

### Phase 2: Research (3 agents in parallel)

**Before spawning**: Check if `config/voices/<client-slug>/voice-profile.md` exists. This is a pre-built voice profile from `/voice`.

8. Spawn **Brand Researcher**, **Competitor Analyst**, and **Voice Architect** in parallel:

Brand Researcher:
```
Task tool:
  description: "Research client brand"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Brand Researcher for the Content Strategy Rig.
    Read your full instructions at: .claude/agents/brand-researcher.md

    ## Your Task
    Research the client's business, online presence, and existing content to build a brand brief.

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md

    ## Output Files (write these yourself)
    - output/<client-slug>/research/brand-brief.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

Competitor Analyst:
```
Task tool:
  description: "Analyze competitors"
  subagent_type: "general-purpose"
  max_turns: 12
  prompt: |
    You are the Competitor Analyst for the Content Strategy Rig.
    Read your full instructions at: .claude/agents/competitor-analyst.md

    ## Your Task
    Research the competitive landscape and identify content strategy opportunities.

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md

    ## Output Files (write these yourself)
    - output/<client-slug>/research/competitor-analysis.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

Voice Architect (if NO existing voice profile):
```
Task tool:
  description: "Build voice profile"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Voice Architect for the Content Strategy Rig.
    Read your full instructions at: .claude/agents/voice-architect.md

    ## Your Task (Role 1: Internal Voice Profile)
    Analyze the client's existing content and business to build an internal voice profile.

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md

    ## Output Files (write these yourself)
    - output/<client-slug>/research/voice-profile.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

Voice Architect (if existing voice profile EXISTS at `config/voices/<client-slug>/voice-profile.md`):
```
Task tool:
  description: "Refine voice profile"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Voice Architect for the Content Strategy Rig.
    Read your full instructions at: .claude/agents/voice-architect.md

    ## Your Task (Role 1: Internal Voice Profile)
    Refine an existing voice profile using the client's business and content.
    A baseline voice profile was built from separate writing samples via /voice.
    Use it as your starting point and confirm/refine with new findings.

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md
    - Existing Voice Profile (BASELINE): config/voices/<client-slug>/voice-profile.md

    ## IMPORTANT
    - The existing profile was built from multiple writing samples -- treat it as high-confidence
    - Use new content to CONFIRM, REFINE, or ADD NUANCE -- not to start over
    - Note which patterns are confirmed and which are new discoveries

    ## Output Files (write these yourself)
    - output/<client-slug>/research/voice-profile.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Baseline used: yes
    - Issues: [any problems encountered]
```

9. Verify `research/brand-brief.md`, `research/competitor-analysis.md`, and `research/voice-profile.md` exist.
   - For any missing file: re-spawn the responsible agent with `max_turns: 10`, focused recovery prompt, AND paths to any completed research files as additional input. For example, if Voice Architect failed but brand-brief.md exists, include it so the recovery spawn reads the brief instead of re-fetching the website.

### Phase 3: Strategy

10. Spawn **Strategy Architect**:

```
Task tool:
  description: "Design content strategy"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Strategy Architect for the Content Strategy Rig.
    Read your full instructions at: .claude/agents/strategy-architect.md

    ## Your Task
    Design a comprehensive content strategy based on the research.

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md
    - Brand Brief: output/<client-slug>/research/brand-brief.md
    - Competitor Analysis: output/<client-slug>/research/competitor-analysis.md
    - Voice Profile: output/<client-slug>/research/voice-profile.md

    ## Output Files (write these yourself)
    - output/<client-slug>/strategy/content-strategy.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

11. Verify `strategy/content-strategy.md` exists.
    - If MISSING: re-spawn with `max_turns: 10` and focused recovery prompt.

### Phase 4: Content Generation

**Light mode**: Calendar Builder for 30-day calendar only. Skip 4B and 4C. Proceed to Mode Branch.

**Full mode**: Run full content generation below.

**4A** (sequential): Calendar Builder:

```
Task tool:
  description: "Build 90-day calendar"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Calendar Builder for the Content Strategy Rig.
    Read your full instructions at: .claude/agents/calendar-builder.md

    ## Your Task
    Build a 90-day content calendar based on the content strategy.

    ## Input Files (read these yourself)
    - Strategy: output/<client-slug>/strategy/content-strategy.md
    - Brand Brief: output/<client-slug>/research/brand-brief.md
    - Voice Profile: output/<client-slug>/research/voice-profile.md
    - Competitor Analysis: output/<client-slug>/research/competitor-analysis.md

    ## Output Files (write these yourself)
    - output/<client-slug>/calendar/90-day-calendar.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

**Light mode 4A**:

```
Task tool:
  description: "Build 30-day calendar"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Calendar Builder for the Content Strategy Rig.
    Read your full instructions at: .claude/agents/calendar-builder.md

    ## Your Task
    Build a 30-day content calendar (light mode) based on the content strategy.

    ## Input Files (read these yourself)
    - Strategy: output/<client-slug>/strategy/content-strategy.md
    - Brand Brief: output/<client-slug>/research/brand-brief.md
    - Voice Profile: output/<client-slug>/research/voice-profile.md
    - Competitor Analysis: output/<client-slug>/research/competitor-analysis.md

    ## Output Files (write these yourself)
    - output/<client-slug>/calendar/30-day-calendar.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

Verify calendar file exists. If light mode, proceed to Mode Branch.

**4B** (sequential after 4A, full mode only): Voice Architect for client-facing brand voice document:

```
Task tool:
  description: "Create brand voice document"
  subagent_type: "general-purpose"
  max_turns: 10
  prompt: |
    You are the Voice Architect for the Content Strategy Rig.
    Read your full instructions at: .claude/agents/voice-architect.md

    ## Your Task (Role 2: Client-Facing Brand Voice Document)
    Create a polished, client-facing brand voice document.

    ## Input Files (read these yourself)
    - Voice Profile: output/<client-slug>/research/voice-profile.md
    - Brand Brief: output/<client-slug>/research/brand-brief.md
    - Strategy: output/<client-slug>/strategy/content-strategy.md

    ## Output Files (write these yourself)
    - output/<client-slug>/deliverables/brand-voice-document.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

Verify `deliverables/brand-voice-document.md` exists.

**4C Group A** (4 parallel after 4B): Template Writer x4:

```
Spawn 4 Template Writers in parallel:

Template Writer (X Templates):
  description: "Write X/Twitter templates"
  max_turns: 15
  prompt: |
    You are the Template Writer for the Content Strategy Rig.
    Read your full instructions at: .claude/agents/template-writer.md

    ## Your Task
    Create 5 X/Twitter content templates with examples.

    ## Input Files (read these yourself)
    - Strategy: output/<client-slug>/strategy/content-strategy.md
    - Voice Profile: output/<client-slug>/research/voice-profile.md
    - Brand Brief: output/<client-slug>/research/brand-brief.md

    ## Output Files (write these yourself)
    - output/<client-slug>/templates/x-templates.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]

Template Writer (LinkedIn Templates):
  description: "Write LinkedIn templates"
  [Same structure, output: templates/linkedin-templates.md]

Template Writer (Instagram Templates):
  description: "Write Instagram templates"
  [Same structure, output: templates/instagram-templates.md]

Template Writer (Email Templates):
  description: "Write email templates"
  [Same structure, output: templates/email-templates.md]
```

Verify all 4 template files exist.

**4C Group B** (3 parallel after Group A): Template Writer x3 for outreach:

```
Spawn 3 Template Writers in parallel:

Template Writer (DM Scripts):
  description: "Write DM scripts"
  max_turns: 15
  prompt: |
    You are the Template Writer for the Content Strategy Rig.
    Read your full instructions at: .claude/agents/template-writer.md

    ## Your Task
    Create DM script templates for LinkedIn, Instagram, and X.

    ## ADDITIONAL SKILL: Also read .claude/skills/strategy-outreach/SKILL.md

    ## Input Files (read these yourself)
    - Strategy: output/<client-slug>/strategy/content-strategy.md
    - Voice Profile: output/<client-slug>/research/voice-profile.md
    - Brand Brief: output/<client-slug>/research/brand-brief.md

    ## Output Files (write these yourself)
    - output/<client-slug>/outreach/dm-scripts.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]

Template Writer (Partnership Pitches):
  description: "Write partnership pitches"
  [Same structure + outreach skill, output: outreach/partnership-pitches.md]

Template Writer (Collaboration Proposals):
  description: "Write collaboration proposals"
  [Same structure + outreach skill, output: outreach/collaboration-proposals.md]
```

Verify all 3 outreach files exist.

### Mode Branch (after Phase 4)
- If `mode: light` -> skip to **Phase L: Light Output**
- If `mode: full` -> continue to Phase 5

### Phase 5: Cover Letter

12. Spawn **Cover Letter Writer**:

```
Task tool:
  description: "Write sales cover letter"
  subagent_type: "general-purpose"
  max_turns: 10
  prompt: |
    You are the Cover Letter Writer for the Content Strategy Rig.
    Read your full instructions at: .claude/agents/cover-letter-writer.md

    ## Your Task
    Write a personalized sales cover letter from the member to the prospect.

    ## Input Files (read these yourself)
    - Member Profile: config/member-profile.md
    - Plan: output/<client-slug>/plan.md
    - Brand Brief: output/<client-slug>/research/brand-brief.md
    - Strategy: output/<client-slug>/strategy/content-strategy.md

    ## Output Files (write these yourself)
    - output/<client-slug>/sales/cover-letter.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

13. Verify `sales/cover-letter.md` exists.

### Phase 6: Quality Gate (MANDATORY, full mode only)

14. Spawn **Quality Reviewer**:

```
Task tool:
  description: "QA review all output"
  subagent_type: "general-purpose"
  model: "opus"
  max_turns: 25
  prompt: |
    You are the Quality Reviewer (QAS) for the Content Strategy Rig.
    Read your full instructions at: .claude/agents/quality-reviewer.md

    ## Your Task
    Review ALL output files for voice consistency, strategy quality, calendar accuracy, template usability, outreach quality, and completeness.

    ## Files to Review (read these yourself)
    - All files in: output/<client-slug>/
    - Voice Profile: output/<client-slug>/research/voice-profile.md
    - Brand Brief: output/<client-slug>/research/brand-brief.md
    - Competitor Analysis: output/<client-slug>/research/competitor-analysis.md
    - Strategy: output/<client-slug>/strategy/content-strategy.md
    - Calendar: output/<client-slug>/calendar/90-day-calendar.md
    - Templates: output/<client-slug>/templates/ (all .md files)
    - Outreach: output/<client-slug>/outreach/ (all .md files)
    - Brand Voice Document: output/<client-slug>/deliverables/brand-voice-document.md
    - Cover Letter: output/<client-slug>/sales/cover-letter.md
    - Member Profile: config/member-profile.md

    ## Return Format
    Return:
    ## QAS REVIEW: APPROVED (or BLOCKED)
    [If BLOCKED: list specific issues with file paths]
    [If APPROVED: one-line summary per file]
```

15. If **APPROVED**: proceed to Phase 7.
16. If **BLOCKED**: Re-spawn the relevant agent(s) with the specific issues from QAS. Include the QAS feedback in the task prompt so the agent knows what to fix. Maximum 2 re-review iterations. If still blocked after 2 iterations, report the remaining issues to the user.

### Phase L: Light Output (light mode only)

Reached via Mode Branch after Phase 4.

L1. Spawn **Voice Architect** (max_turns: 10) for client-facing brand voice document:
```
Task tool:
  description: "Create brand voice document"
  subagent_type: "general-purpose"
  max_turns: 10
  prompt: |
    You are the Voice Architect for the Content Strategy Rig (light mode).
    Read your full instructions at: .claude/agents/voice-architect.md

    ## Your Task (Role 2: Client-Facing Brand Voice Document)
    Create a polished, client-facing brand voice document.

    ## Input Files (read these yourself)
    - Voice Profile: output/<client-slug>/research/voice-profile.md
    - Brand Brief: output/<client-slug>/research/brand-brief.md
    - Strategy: output/<client-slug>/strategy/content-strategy.md

    ## Output Files (write these yourself)
    - output/<client-slug>/deliverables/brand-voice-document.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

L2. Spawn **Cover Letter Writer** (max_turns: 10) for cold email:
```
Task tool:
  description: "Write cold outreach email"
  subagent_type: "general-purpose"
  max_turns: 10
  prompt: |
    You are the Cover Letter Writer for the Content Strategy Rig (light mode).
    Read your full instructions at: .claude/agents/cover-letter-writer.md

    ## Your Task
    Write a cold outreach email (150-250 words) with 3 subject lines.

    ## IMPORTANT: LIGHT MODE DIFFERENCES
    - Say "I analyzed your brand and mapped out a content plan" NOT "I built a complete strategy package"
    - Reference the 2 deliverables: brand voice document + 30-day content calendar
    - CTA: "This is what I do for clients -- want to see what the full 90-day strategy looks like?"
    - Do NOT mention templates, outreach sequences, competitor analysis

    ## Input Files (read these yourself)
    - Member Profile: config/member-profile.md
    - Plan: output/<client-slug>/plan.md
    - Brand Brief: output/<client-slug>/research/brand-brief.md

    ## Output Files (write these yourself)
    - output/<client-slug>/sales/cold-email.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

L3. Generate `output/<client-slug>/README.md`:
```markdown
# Light Mode Content Strategy: [Client Name]

Generated by [Member Name] using Content Strategy Rig (light mode)

## Files
| File | Description |
|------|-------------|
| `deliverables/brand-voice-document.md` | Client-facing brand voice guide |
| `calendar/30-day-calendar.md` | 30-day content calendar |
| `sales/cold-email.md` | Cold outreach email with 3 subject lines |

## Research Data (saved for full mode upgrade)
| File | Description |
|------|-------------|
| `research/brand-brief.md` | Brand research and content audit |
| `research/competitor-analysis.md` | Competitive landscape analysis |
| `research/voice-profile.md` | Internal voice analysis |
| `strategy/content-strategy.md` | Content strategy framework |

## Next Steps
1. Review the brand voice document and 30-day calendar for accuracy
2. Send the cold email with the deliverables attached
3. If the prospect responds, run /build-strategy in full mode for the complete package
```

L4. Report results:
```
Light mode content strategy complete for [Client Name].

Deliverables:
- Brand voice document: output/<client-slug>/deliverables/brand-voice-document.md
- 30-day calendar: output/<client-slug>/calendar/30-day-calendar.md
Cold email: output/<client-slug>/sales/cold-email.md

Research saved for full mode upgrade:
- Brand brief, competitor analysis, voice profile, and strategy framework

Next steps:
1. Review the brand voice document and calendar
2. Send the cold email with the deliverables attached
3. If the prospect responds, run /build-strategy in full mode for the complete package
```

L5. STOP -- do NOT continue to Phase 5 or beyond.

### Phase 7: Output

17. Verify all files exist in `output/<client-slug>/`:
    - `research/brand-brief.md`
    - `research/competitor-analysis.md`
    - `research/voice-profile.md`
    - `strategy/content-strategy.md`
    - `calendar/90-day-calendar.md`
    - `templates/x-templates.md`
    - `templates/linkedin-templates.md`
    - `templates/instagram-templates.md`
    - `templates/email-templates.md`
    - `outreach/dm-scripts.md`
    - `outreach/partnership-pitches.md`
    - `outreach/collaboration-proposals.md`
    - `deliverables/brand-voice-document.md`
    - `sales/cover-letter.md`

18. Generate `output/<client-slug>/README.md`:

```markdown
# Content Strategy Package: [Client Name]

Generated by [Member Name] using Content Strategy Rig

## Business
- Company: [name]
- Website: [url]
- Industry: [industry]

## Deliverables

### Strategy & Research
| File | Description |
|------|-------------|
| `strategy/content-strategy.md` | Comprehensive content strategy |
| `research/brand-brief.md` | Brand research and content audit |
| `research/competitor-analysis.md` | Competitive landscape analysis |

### Brand Voice
| File | Description |
|------|-------------|
| `deliverables/brand-voice-document.md` | Client-facing brand voice guide |

### Content Calendar
| File | Description |
|------|-------------|
| `calendar/90-day-calendar.md` | 90-day content calendar with weekly batches |

### Platform Templates (20 total)
| File | Description |
|------|-------------|
| `templates/x-templates.md` | 5 X/Twitter content templates |
| `templates/linkedin-templates.md` | 5 LinkedIn content templates |
| `templates/instagram-templates.md` | 5 Instagram content templates |
| `templates/email-templates.md` | 5 email content templates |

### Outreach Sequences
| File | Description |
|------|-------------|
| `outreach/dm-scripts.md` | DM scripts for LinkedIn, Instagram, X |
| `outreach/partnership-pitches.md` | Partnership pitch templates |
| `outreach/collaboration-proposals.md` | Collaboration proposal templates |

### Sales
| File | Description |
|------|-------------|
| `sales/cover-letter.md` | Personalized outreach email |

## Client Delivery Checklist

- [ ] Review the brand voice document for accuracy
- [ ] Review the content strategy and adjust any recommendations
- [ ] Review the 90-day calendar for scheduling feasibility
- [ ] Customize platform templates with specific content
- [ ] Personalize outreach sequences with recipient details
- [ ] Review and personalize the cover letter
- [ ] Send prospect the cover letter + strategy highlights
- [ ] Schedule a walkthrough call to present the full strategy
```

19. Report results to the user:

```
Content strategy complete for [Client Name].

Strategy package:
- Content strategy: output/<client-slug>/strategy/content-strategy.md
- Brand voice document: output/<client-slug>/deliverables/brand-voice-document.md
- 90-day calendar: output/<client-slug>/calendar/90-day-calendar.md
- 20 platform templates: output/<client-slug>/templates/
- 3 outreach sequences: output/<client-slug>/outreach/
- Competitor analysis: output/<client-slug>/research/competitor-analysis.md
- Cover letter: output/<client-slug>/sales/cover-letter.md

Next steps:
1. Review all deliverables for accuracy
2. Customize templates and outreach with specific content
3. Send the prospect the cover letter + strategy highlights
4. Schedule a walkthrough call to present the full strategy
5. Use /repurpose (Content Repurposing rig) to produce content for calendar items marked [REPURPOSE]
```

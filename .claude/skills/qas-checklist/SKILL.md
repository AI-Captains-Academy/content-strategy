---
name: QAS Checklist (Content Strategy)
version: 1.0.0
description: Consolidated validation criteria for the Quality Reviewer agent. Contains all quality checks, deliverable requirements, voice consistency rules, and common failure patterns. This is the ONLY skill file the QAS needs to read.
---

# QAS Checklist -- Content Strategy

This file contains everything you need to validate a content strategy batch. You do NOT need to read the individual domain skill files (brand-voice, content-strategy-frameworks, platform-strategy, content-calendar, strategy-outreach). All validation criteria are consolidated here.

## Reading Strategy (CRITICAL)

Read output files in this priority order to manage your turn budget:
1. **Voice profile first**: `research/voice-profile.md` (your reference for all voice checks)
2. **Strategy document**: `strategy/content-strategy.md` (the core strategy)
3. **Brand voice document**: `deliverables/brand-voice-document.md` (client-facing deliverable)
4. **Calendar**: `calendar/90-day-calendar.md` or `calendar/30-day-calendar.md`
5. **Templates**: `templates/*.md` (platform content templates)
6. **Outreach sequences**: `outreach/*.md` (DM scripts, pitches, proposals)
7. **Sales files**: `sales/cover-letter.md` or `sales/cold-email.md`
8. **Research for reference**: `research/brand-brief.md`, `research/competitor-analysis.md`

Use Grep before deep reading:
- `Grep for "[VERIFY]"` -- catches unverified claims
- `Grep for "[PLACEHOLDER]"` -- catches unfilled placeholders
- `Grep for "\[[A-Z]"` -- catches leftover instruction brackets

---

## Voice Consistency Checks (Priority #1)

Voice consistency across all deliverables is the single most important quality signal.

- [ ] Brand voice document is specific and actionable (not generic "professional yet approachable")
- [ ] Vocabulary guide includes concrete examples, not just adjectives
- [ ] Avoid list has at least 5 specific words/phrases with explanations
- [ ] Platform adaptation section covers ALL platforms in the strategy
- [ ] Voice Dos/Don'ts include before/after examples
- [ ] Sample voice test phrases are distinctive to this brand (not interchangeable with any business)
- [ ] Templates follow the voice guidelines in the brand voice document
- [ ] Calendar content briefs use language consistent with the voice document
- [ ] Outreach sequences match the member's niche tone (from member-profile.md)

**Red flags**:
- Brand voice document that could apply to any business in the industry
- "Professional yet approachable" without concrete examples
- Templates that sound generic or obviously AI-generated
- Calendar briefs that contradict the voice document's tone guidelines

---

## Strategy Quality Checks

### Content Strategy Document
- [ ] Business goals clearly stated and connected to content approach
- [ ] 3-5 content pillars defined with descriptions
- [ ] Content pillars are specific to this business (not generic "industry thought leadership")
- [ ] Audience segments identified with journey stage mapping
- [ ] Competitive positioning articulated (how this brand's content will differ)
- [ ] Content mix ratio specified (value / trust / ask)
- [ ] Platform selection justified (not "be everywhere" -- specific platform choices with reasoning)
- [ ] 90-day strategy arc defined with month-by-month progression
- [ ] Content Repurposing Recommendations section included
- [ ] Metrics and KPIs specified for each platform

### Competitor Analysis
- [ ] 3-5 competitors analyzed
- [ ] Platform presence mapped per competitor
- [ ] Content frequency and types documented
- [ ] Engagement levels noted
- [ ] Gaps and opportunities identified
- [ ] No fabricated claims about competitor metrics (hedge if uncertain)
- [ ] Specific opportunities tied back to the strategy document

---

## Calendar Quality Checks

### 30-Day Calendar (Light Mode)
- [ ] 4 weekly batches with daily assignments
- [ ] Monthly theme stated
- [ ] Content pillars assigned to each item
- [ ] Platform variety (not all LinkedIn, not all X)
- [ ] Content type variety per week (educational, story, engagement, promotional)
- [ ] Anchor content marked [ANCHOR]
- [ ] Repurposing candidates marked [REPURPOSE]
- [ ] Realistic frequency for a solopreneur/small team
- [ ] Content summary with totals

### 90-Day Calendar (Full Mode)
- [ ] All checks from 30-Day plus:
- [ ] 3 monthly themes with progression (foundation -> growth -> conversion)
- [ ] 12 weekly batches
- [ ] Content briefs per item (2-3 sentences with hook idea)
- [ ] Blog post schedule integrated (2-4/month)
- [ ] Email sends scheduled (1/week)
- [ ] Month-over-month themes build on each other
- [ ] Pillar balance across all 90 days (all pillars represented roughly equally)
- [ ] Monthly summaries with totals

### Calendar Common Failures
- Generic topic descriptions ("post about marketing" vs. "Share the 3-email welcome sequence framework from Pillar 2")
- Same content type every day (all listicles, all hot takes)
- Unrealistic posting frequency
- No anchor content marked
- No repurposing candidates identified
- Pillar imbalance (one pillar gets 60% of content)

---

## Template Quality Checks

### Platform Templates (x, linkedin, instagram, email)
- [ ] 5 templates per platform file
- [ ] Each template has clear structure with labeled placeholders
- [ ] At least 1 filled-in example per template
- [ ] Customization notes explain what to change
- [ ] Character limits and formatting rules noted
- [ ] Voice integration notes included
- [ ] Templates are specific enough to be useful (not just "[write something here]")
- [ ] Templates match the platform conventions in the strategy

### Template Common Failures
- Placeholders without instructions ("[TOPIC]" vs. "[TOPIC -- choose from your Pillar 1 cluster topics]")
- Templates that are too rigid (no room for voice adaptation)
- Templates that are too loose (just bullet points with no structure)
- Missing examples (every template needs at least one filled version)
- Wrong platform conventions (LinkedIn formatting on X templates)

---

## Outreach Sequence Checks

### DM Scripts
- [ ] Platform-specific (LinkedIn vs. Instagram vs. X)
- [ ] 3-5 script variations per platform
- [ ] Value-first approach (gives before asking)
- [ ] Short (3-5 sentences for DMs)
- [ ] Specific placeholders for recipient customization
- [ ] No desperate or pushy language
- [ ] Clear, soft CTA

### Partnership Pitches
- [ ] Mutual value proposition (not one-sided)
- [ ] Specific collaboration idea (not "let's work together")
- [ ] Social proof included
- [ ] Clear next step
- [ ] Professional but warm tone

### Collaboration Proposals
- [ ] Formal structure with clear sections
- [ ] Timeline and deliverables outlined
- [ ] Audience overlap addressed
- [ ] Past results or social proof
- [ ] Specific next steps

---

## Cover Letter Checks

- [ ] Written from member's perspective (first person, "I analyzed...", "I built...")
- [ ] References specific content or business details of the prospect
- [ ] Mentions the specific deliverables that were created
- [ ] 150-250 words
- [ ] 3 subject line options (proof hook, gap hook, curiosity hook)
- [ ] Single gap focus (content strategy opportunity)
- [ ] No pricing mentioned
- [ ] No corporate filler phrases ("I hope this finds you well", "I was blown away by")
- [ ] Soft CTA with member contact info (name/email from member profile)
- [ ] Tone matches member's niche from profile

---

## Cross-Deliverable Consistency

- [ ] Content pillars in strategy match content pillars in calendar
- [ ] Platforms in strategy match platforms in calendar and templates
- [ ] Voice guidelines in brand voice doc match voice in templates
- [ ] Calendar items match strategy's content mix ratios (approximately)
- [ ] Outreach sequences reference deliverables that actually exist
- [ ] Cover letter mentions deliverables that were actually produced
- [ ] Client/business name spelled consistently everywhere
- [ ] No contradictions between strategy and calendar
- [ ] Competitor names consistent between competitor analysis and strategy

---

## Common Failure Patterns (Grep for These)

| Pattern | What It Means | How to Check |
|---------|--------------|--------------|
| `[VERIFY]` in output files | Unverified claim needs checking | `Grep for "[VERIFY]" in output/` |
| `[PLACEHOLDER]` in output files | Unfilled template element | `Grep for "[PLACEHOLDER]" in output/` |
| `[` followed by ALL CAPS | Instruction bracket not removed | `Grep for "\[[A-Z]" in output/` |
| "professional yet approachable" | Generic voice description | `Grep for "professional yet approachable" in deliverables/` |
| Same pillar name repeated | Pillar imbalance in calendar | Count pillar assignments across all calendar weeks |
| "let's work together" | Vague outreach CTA | `Grep for "work together" in outreach/` |

---

## Severity Levels

- **CRITICAL**: Must fix. Generic brand voice document (fails uniqueness test), missing deliverables, strategy disconnected from calendar, fabricated competitor data, outreach with pricing, cover letter over 250 words.
- **IMPORTANT**: Should fix. Template missing examples, calendar with pillar imbalance, voice document missing platform adaptation for one platform, outreach slightly too long.

Do NOT flag minor stylistic preferences. Focus on the top 5-10 most impactful issues.

---

## Quick Reference: What Must Exist

### Full Mode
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

### Light Mode
- `research/brand-brief.md`
- `research/competitor-analysis.md`
- `research/voice-profile.md`
- `strategy/content-strategy.md`
- `calendar/30-day-calendar.md`
- `deliverables/brand-voice-document.md`
- `sales/cold-email.md`

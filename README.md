# Content Strategy Rig

A multi-agent rig that produces a full content strategy for any business -- brand voice document, 90-day content calendar, platform templates, outreach sequences, and competitor analysis. Members use it to close $1,500-$5,000 strategy engagements via the "I analyzed your content and built a sample plan" cold outreach motion.

## Requirements

- [Claude Code](https://code.claude.com/docs/en/setup) CLI installed and configured
- [Git](https://git-scm.com/downloads), to copy the rig

## Quick Start

Copy the rig and open it in Claude Code:

```bash
git clone https://github.com/AI-Captains-Academy/content-strategy.git
cd content-strategy
claude
```

Then:

- `/setup` -- Configure your branding, niche, and preferences (run once)
- `/voice` -- (Optional) Pre-build a voice profile for a client from their writing samples
- `/build-strategy` -- Build a content strategy for a client (you'll choose light or full mode)

## Modes

- **Light mode**: Brand voice document + 30-day content calendar + cold email. Fewer tokens, produces a proof-of-concept for initial prospecting.
- **Full mode**: Brand voice document + 90-day calendar + 20 platform templates + 3 outreach sequences + competitor analysis + content strategy + cover letter. The complete deliverable for closing deals.

## Architecture

- 8 agents, 6 skills, 3 commands
- Context-engineered orchestrator (`CLAUDE.md`) -- never reads agent/skill files
- Agents read their own instructions from `.claude/agents/*.md`
- Skills at `.claude/skills/*/SKILL.md` -- domain knowledge for agents
- Quality Reviewer (QAS) is the gate -- reads only `qas-checklist/SKILL.md`
- Light mode skips expensive phases (full calendar, templates, outreach, QAS)
- Voice profiles at `config/voices/<client-slug>/voice-profile.md` -- cross-rig compatible with Content Repurposing

## File Structure

```
content-strategy/
  CLAUDE.md                          # Orchestration hub
  README.md                         # This file
  .claude/
    settings.json                   # Pre-configured permissions
    agents/
      brand-researcher.md           # Phase 2: Brand research
      competitor-analyst.md         # Phase 2: Competitor analysis
      voice-architect.md            # Phase 2 + 4B/L1: Voice profiling + brand voice doc
      strategy-architect.md         # Phase 3: Content strategy design
      calendar-builder.md           # Phase 4A: Content calendar
      template-writer.md            # Phase 4C: Platform templates + outreach
      cover-letter-writer.md        # Phase 5/L: Sales outreach
      quality-reviewer.md           # Phase 6: Quality gate (QAS)
    skills/
      brand-voice/SKILL.md          # Voice analysis frameworks
      content-strategy-frameworks/  # Strategy methodology
      platform-strategy/SKILL.md    # Platform-specific guidance
      content-calendar/SKILL.md     # Calendar building methodology
      strategy-outreach/SKILL.md    # Outreach sequence patterns
      qas-checklist/SKILL.md        # QAS validation criteria
    commands/
      setup.md                      # Member customization wizard
      voice.md                      # Standalone voice profiling
      build-strategy.md             # Main pipeline
  config/
    member-profile.md               # Member business details
    voices/                         # Saved voice profiles (cross-rig)
  output/                           # Generated strategies
```

## Credits

Inspired by the [safe-agentic-workflow](https://github.com/bybren-llc/safe-agentic-workflow) pattern by Bybren LLC.

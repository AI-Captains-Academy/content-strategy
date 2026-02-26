# /voice -- Analyze Writing Voice & Tone

Build a reusable voice profile for a client by analyzing their writing samples. This profile is saved and automatically used by `/build-strategy` for better voice matching from the first run.

## Input: $ARGUMENTS

If arguments provided, treat as the client name. Otherwise ask.

## Context Rules (MANDATORY)

Follow the Context Engineering rules in CLAUDE.md:
- Do NOT read agent or skill files yourself
- Pass file PATHS to agents, not contents
- Agents write to disk directly
- You track status and file paths only

## When to Use

- **Before a first strategy build**: Build a voice profile from the client's existing content so `/build-strategy` nails their voice on the first try
- **For repeat clients**: Establish a persistent voice profile that improves with each engagement
- **Cross-rig**: A profile built here works with the Content Repurposing rig and vice versa

## Pipeline

### Step 1: Collect Client Info

Ask the member:

1. **Client name**: Who are we profiling?
2. **Source method**: How should we analyze their voice?
   - **"auto"**: I'll analyze their content when I run `/build-strategy` (skip this wizard -- default behavior, no profile saved)
   - **"samples"**: I have writing samples to provide (URLs, file paths, or pasted text)
   - **"url"**: Analyze their website/blog/social media (provide URLs)

If "auto" is selected:
```
No separate voice profile needed -- the Voice Architect will analyze the
client's content automatically during /build-strategy.

If you want a stronger voice profile, come back with 2-3 writing samples
from this client and run /voice again.
```
STOP.

### Step 2: Collect Writing Samples

For "samples" or "url" mode:

Ask for **2-5 writing samples** from the client. More samples = better voice profile. Ideal mix:
- A long-form piece (blog post, newsletter, podcast transcript)
- A short-form piece (tweet thread, LinkedIn post, Instagram caption)
- Anything informal (casual email, comment, DM style -- shows their unfiltered voice)

For each sample, accept:
- **URL**: Use WebFetch to retrieve the content
- **File path**: Read from disk
- **Pasted text**: Accept inline

Save all samples to `config/voices/<client-slug>/samples/`:
- `sample-1.md`, `sample-2.md`, etc.
- Each file starts with a header noting the source type and URL/path if applicable

### Step 3: Spawn Voice Architect

Create the client voice directory if it doesn't exist:
```
config/voices/<client-slug>/
  samples/
```

Spawn the Voice Architect agent with the writing samples:

```
Task tool:
  description: "Build client voice profile"
  subagent_type: "general-purpose"
  max_turns: 12
  prompt: |
    You are the Voice Architect for the Content Strategy Rig.
    Read your full instructions at: .claude/agents/voice-architect.md

    ## Your Task
    Build a comprehensive voice profile from multiple writing samples.
    This is a STANDALONE voice analysis (not part of a strategy build).
    Analyze ALL samples to build a unified voice profile.

    ## Input Files (read these yourself)
    - Writing samples: config/voices/<client-slug>/samples/ (read ALL .md files in this directory)

    ## IMPORTANT
    - You have MULTIPLE samples to work from -- cross-reference patterns across all of them
    - Weight patterns that appear in multiple samples more heavily
    - Note any voice shifts between formal/informal samples -- this reveals range
    - If samples span platforms, note how the voice adapts per context

    ## Output Files (write these yourself)
    - config/voices/<client-slug>/voice-profile.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Samples analyzed: [count]
    - Issues: [any problems encountered]
```

### Step 4: Verify & Report

Verify `config/voices/<client-slug>/voice-profile.md` exists.

If missing: re-spawn with `max_turns: 8` and focused recovery prompt.

Report results:

```
Voice profile created for [Client Name].

Saved to: config/voices/<client-slug>/voice-profile.md
Samples analyzed: [count]

This profile will be automatically used when you run /build-strategy for [Client Name].
The Voice Architect will merge this baseline profile with any new content
analysis for the best possible voice matching.

To update: run /voice [client name] again with new or additional samples.
To review: open config/voices/<client-slug>/voice-profile.md

Note: This profile is cross-rig compatible -- it also works with the Content Repurposing rig.
```

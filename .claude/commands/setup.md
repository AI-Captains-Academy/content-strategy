# /setup -- Member Customization Wizard

Walk the member through configuring their Content Strategy instance. Fills out `config/member-profile.md` with their business details, branding, and preferences.

## Input: $ARGUMENTS

No arguments expected. This is an interactive wizard.

## Context Rules (MANDATORY)

Follow the Context Engineering rules in CLAUDE.md:
- This command runs directly (no agent spawning needed)
- Write the completed profile to `config/member-profile.md`

## Pipeline

### Step 1: Welcome

Tell the member:

```
Welcome to Content Strategy setup.

I'll ask you a few questions to configure your branding and preferences.
This only needs to be done once -- your settings will be used for every
content strategy you build.
```

### Step 2: Collect Information

Ask the member for the following information. Collect in this order:

**Your Business**
1. What's your business or agency name?
2. What's your name?
3. What's your website URL?
4. What's your contact email?

**Your Niche**
5. What industry do you primarily serve? (e.g., coaches, SaaS, e-commerce, creators, agencies, general)
6. What terms do your prospects use? (niche-specific language)
7. What are the common pain points in this niche?

**Your Service Packaging**
8. What do you charge for a one-time strategy package? (e.g., $2,500)
9. What do you charge for strategy + implementation retainer? (e.g., $3,500/mo)
10. What do you charge for full content management retainer? (e.g., $5,000/mo)

**Deliverable Branding**
11. What should the deliverable header say? (e.g., "Content Strategy by [Name] | [Business]")
12. What should the footer say? (e.g., "Questions? Email me at [email]")
13. What's your primary brand color? (hex code, e.g., #2563eb)
14. What's your accent color? (hex code, e.g., #f59e0b)

**Preferences**
15. Default platforms? (all / custom selection)
16. Include outreach sequences? (yes / no)
17. Include competitor analysis? (yes / no)
18. Preferred content pillars? (leave blank for auto-discovery based on client research)

### Step 3: Write Profile

Write the completed profile to `config/member-profile.md`:

```markdown
# Member Profile

## Your Business
- Business name: [answer]
- Your name: [answer]
- Website: [answer]
- Email: [answer]

## Your Niche
- Target industry: [answer]
- Niche-specific language: [answer]
- Common pain points in this niche: [answer]

## Your Service Packaging
- Strategy package price (one-time): [answer]
- Strategy + implementation retainer (monthly): [answer]
- Full content management retainer (monthly): [answer]

## Deliverable Branding
- Report header: [answer]
- Footer: [answer]
- Primary color: [answer]
- Accent color: [answer]

## Preferences
- Default platforms: [answer]
- Include outreach sequences: [answer]
- Include competitor analysis: [answer]
- Preferred content pillars: [answer]
```

### Step 4: Confirm

Tell the member:

```
Setup complete. Your profile is saved at config/member-profile.md.

You can edit it anytime. Next steps:

  /build-strategy  -- Build a content strategy for a client
  /voice           -- (Optional) Pre-build a voice profile for a client
                     by analyzing their writing samples. This gives
                     /build-strategy a head start on matching their voice.

Note: Tool permissions are pre-configured in .claude/settings.local.json.
You won't need to approve individual tool calls during strategy builds.
```

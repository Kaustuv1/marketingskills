# CLAUDE.md

Guidelines for AI agents (specifically Claude Code) working in this repository.
For cross-agent guidelines, see `AGENTS.md`.

## Repository Overview

This repository contains **Agent Skills** for AI agents following the [Agent Skills specification](https://agentskills.io/specification.md). Skills install to `.agents/skills/` (the cross-agent standard). This repo also serves as a **Claude Code plugin marketplace** via `.claude-plugin/marketplace.json`.

- **Name**: Marketing Skills
- **GitHub**: [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)
- **Creator**: Corey Haines
- **License**: MIT
- **Current skill versions**: All 32 skills at `1.1.0` (see `VERSIONS.md`)

## Repository Structure

```
marketingskills/
├── .claude-plugin/
│   └── marketplace.json       # Claude Code plugin marketplace manifest
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── config.yml
│   │   └── skill-request.yml  # Issue template for new skill requests
│   ├── PULL_REQUEST_TEMPLATE/ # PR templates (new-skill, skill-update, docs)
│   ├── scripts/
│   │   └── sync-skills.js     # Syncs skills to marketplace manifest
│   └── workflows/
│       ├── sync-skills.yml    # Auto-syncs marketplace manifest on push
│       └── validate-skill.yml # Validates skills on PRs
├── skills/                    # 32 Agent Skills
│   └── skill-name/
│       ├── SKILL.md           # Required skill file
│       ├── references/        # Optional - detailed docs (loaded on demand)
│       ├── scripts/           # Optional - executable code
│       └── assets/            # Optional - templates, data files
├── tools/
│   ├── clis/                  # 62 zero-dependency Node.js CLI tools
│   ├── integrations/          # 68 API integration guides per tool
│   └── REGISTRY.md            # Tool index with capabilities
├── AGENTS.md                  # Cross-agent guidelines (CLAUDE.md symlinked here previously)
├── CLAUDE.md                  # This file — Claude Code-specific guidelines
├── CONTRIBUTING.md
├── LICENSE
├── README.md
├── VERSIONS.md                # Skill version history and changelog
├── validate-skills.sh         # Custom bash skill validator
└── validate-skills-official.sh # Validator using agentskills/skills-ref library
```

## Build / Lint / Test Commands

**Skills** are content-only (no build step). Validate with either script:

```bash
# Custom bash validator (no dependencies)
./validate-skills.sh

# Official skills-ref validator (clones agentskills/agentskills, requires Python/uv)
./validate-skills-official.sh
```

Manual checks when adding/editing a skill:
- YAML frontmatter is valid and present
- `name` field matches directory name exactly
- `name` is 1-64 chars, lowercase alphanumeric and hyphens only
- `description` is 1-1024 characters with trigger phrases
- `SKILL.md` is under 500 lines

**CLI tools** (`tools/clis/*.js`) are zero-dependency Node.js scripts (Node 18+). Verify with:

```bash
node --check tools/clis/<name>.js          # Syntax check
node tools/clis/<name>.js                  # Show usage (no args = help)
node tools/clis/<name>.js <cmd> --dry-run  # Preview request without sending
```

## GitHub Actions / CI

Two workflows run automatically:

| Workflow | Trigger | What it does |
|----------|---------|--------------|
| `validate-skill.yml` | PRs touching `skills/` | Validates frontmatter, name rules, description length |
| `sync-skills.yml` | Push to `main` | Runs `sync-skills.js` to update `.claude-plugin/marketplace.json` |

The `sync-skills.js` script reads all `skills/*/SKILL.md` files and regenerates the marketplace manifest. After adding or renaming a skill, the manifest is updated automatically on merge to `main`.

## Agent Skills Specification

Skills follow the [Agent Skills spec](https://agentskills.io/specification.md).

### Required Frontmatter

```yaml
---
name: skill-name
description: What this skill does and when to use it. Include trigger phrases.
---
```

### Frontmatter Field Constraints

| Field         | Required | Constraints                                                      |
|---------------|----------|------------------------------------------------------------------|
| `name`        | Yes      | 1-64 chars, lowercase `a-z`, numbers, hyphens. Must match dir.   |
| `description` | Yes      | 1-1024 chars. Describe what it does and when to use it.          |
| `license`     | No       | License name (default: MIT)                                      |
| `metadata`    | No       | Key-value pairs (author, version, etc.)                          |

### Name Field Rules

- Lowercase letters, numbers, and hyphens only
- Cannot start or end with hyphen
- No consecutive hyphens (`--`)
- Must match parent directory name exactly

**Valid**: `page-cro`, `email-sequence`, `ab-test-setup`
**Invalid**: `Page-CRO`, `-page`, `page--cro`

### Optional Skill Directories

```
skills/skill-name/
├── SKILL.md        # Required - main instructions (<500 lines)
├── references/     # Optional - detailed docs loaded on demand
├── scripts/        # Optional - executable code
└── assets/         # Optional - templates, data files
```

## Writing Style Guidelines

### Structure

- Keep `SKILL.md` under 500 lines (move details to `references/`)
- Use H2 (`##`) for main sections, H3 (`###`) for subsections
- Use bullet points and numbered lists liberally
- Short paragraphs (2-4 sentences max)

### Tone

- Direct and instructional
- Second person ("You are a conversion rate optimization expert")
- Professional but approachable

### Formatting

- Bold (`**text**`) for key terms
- Code blocks for examples and templates
- Tables for reference data
- No excessive emojis

### Clarity Principles

- Clarity over cleverness
- Specific over vague
- Active voice over passive
- One idea per section

### Description Field Best Practices

The `description` is critical for skill discovery. Include:
1. What the skill does
2. When to use it (trigger phrases)
3. Related skills for scope boundaries

```yaml
description: When the user wants to optimize conversions on any marketing page. Use when the user says "CRO," "conversion rate optimization," "this page isn't converting." For signup flows, see signup-flow-cro.
```

## Available Skills (32 total)

### Conversion Optimization
- `page-cro` — Any marketing page
- `signup-flow-cro` — Registration and trial activation flows
- `onboarding-cro` — Post-signup activation and time-to-value
- `form-cro` — Lead capture and contact forms (not signup)
- `popup-cro` — Modals, overlays, slide-ins, banners
- `paywall-upgrade-cro` — In-app upgrade moments and feature gates

### Content & Copy
- `copywriting` — Marketing page copy
- `copy-editing` — Edit and polish existing copy
- `cold-email` — B2B cold outreach emails and sequences
- `email-sequence` — Automated email flows and drip campaigns
- `social-content` — Social media content (LinkedIn, Twitter/X, Instagram)

### SEO & Discovery
- `seo-audit` — Technical and on-page SEO diagnostics
- `ai-seo` — AI search optimization (AEO, GEO, LLMO, AI Overviews)
- `programmatic-seo` — Scaled page generation from data/templates
- `site-architecture` — Page hierarchy, navigation, URL structure
- `competitor-alternatives` — Comparison and alternative pages
- `schema-markup` — Structured data and rich results

### Paid & Distribution
- `paid-ads` — Google, Meta, LinkedIn ad campaigns
- `ad-creative` — Bulk ad creative generation and iteration

### Measurement & Testing
- `analytics-tracking` — Event tracking setup (GA4, Mixpanel, Segment)
- `ab-test-setup` — Experiment design and statistical planning

### Growth & Retention
- `churn-prevention` — Cancel flows, save offers, dunning, payment recovery
- `free-tool-strategy` — Marketing tools and calculators
- `referral-program` — Referral and affiliate programs

### Strategy & Monetization
- `content-strategy` — Content planning and topic selection
- `marketing-ideas` — 140 SaaS marketing tactics
- `marketing-psychology` — Mental models and behavioral science
- `launch-strategy` — Product launches and announcements
- `pricing-strategy` — Pricing, packaging, and monetization

### Sales & RevOps
- `product-marketing-context` — Foundation context document (read by all skills first)
- `revops` — Lead lifecycle, scoring, routing, pipeline management
- `sales-enablement` — Sales decks, one-pagers, objection handling, demo scripts

## Claude Code Plugin

This repo serves as a Claude Code plugin marketplace. The manifest at `.claude-plugin/marketplace.json` is auto-generated by `sync-skills.js` on push to `main`.

Install via Claude Code:

```bash
/plugin marketplace add coreyhaines31/marketingskills
/plugin install marketing-skills
```

See [Claude Code plugins documentation](https://code.claude.com/docs/en/plugins.md) for details.

## Tool Integrations

62 zero-dependency Node.js CLI tools and 68 integration guides for agent-compatible marketing tools.

- **Tool discovery**: Read `tools/REGISTRY.md` to see all tools and capabilities
- **Integration details**: See `tools/integrations/{tool}.md` for API endpoints, auth, and common operations
- **MCP-enabled tools**: ga4, stripe, mailchimp, google-ads, resend, zapier, zoominfo, clay, supermetrics, coupler, outreach, crossbeam

Skills cross-reference relevant tools. Examples:
- `referral-program` → rewardful, tolt, dub-co, mention-me guides
- `analytics-tracking` → ga4, mixpanel, segment guides
- `email-sequence` → customer-io, mailchimp, resend guides
- `paid-ads` → google-ads, meta-ads, linkedin-ads guides

## Checking for Updates

When using any skill from this repository:

1. **Once per session**, on first skill use, check for updates:
   - Fetch `VERSIONS.md` from GitHub: https://raw.githubusercontent.com/coreyhaines31/marketingskills/main/VERSIONS.md
   - Compare versions against local skill files

2. **Only prompt if meaningful**:
   - 2 or more skills have updates, OR
   - Any skill has a major version bump (e.g., 1.x → 2.x)

3. **Non-blocking notification** at end of response:
   ```
   ---
   Skills update available: X marketing skills have updates.
   Say "update skills" to update automatically, or run `git pull` in your marketingskills folder.
   ```

4. **If user says "update skills"**: run `git pull` in the marketingskills directory and confirm what was updated.

## Git Workflow

### Branch Naming

- New skills: `feature/skill-name`
- Improvements: `fix/skill-name-description`
- Documentation: `docs/description`

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat: add skill-name skill`
- `fix: improve clarity in page-cro`
- `docs: update README`

### Pull Request Checklist

- [ ] `name` matches directory name exactly
- [ ] `name` follows naming rules (lowercase, hyphens, no `--`)
- [ ] `description` is 1-1024 chars with trigger phrases
- [ ] `SKILL.md` is under 500 lines
- [ ] `./validate-skills.sh` passes with no errors
- [ ] No sensitive data or credentials

## Product Marketing Context

The `product-marketing-context` skill is the **foundation** — every other skill checks `.agents/product-marketing-context.md` first to understand the product, audience, and positioning before acting.

- Primary path: `.agents/product-marketing-context.md`
- Fallback (legacy): `.claude/product-marketing-context.md`

To upgrade from the legacy path:
```bash
mkdir -p .agents
mv .claude/product-marketing-context.md .agents/product-marketing-context.md
```

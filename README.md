# 🔍 website-analyzer

A Claude skill for comprehensive, multi-dimensional website analysis — covering frontend design, UX, brand philosophy, business goals, target audience, SEO, performance, conversion architecture, and technical stack inference.

## What It Does

When you ask Claude to **review, audit, analyze, evaluate, or critique a website**, this skill activates and produces a structured, actionable report across 12 dimensions — going far beyond surface-level design feedback to assess the site as a business asset.

## Trigger Phrases

This skill activates on phrases like:

- "Review this website: [URL]"
- "Analyze my landing page"
- "Audit [URL] for SEO and UX"
- "Roast my site"
- "What do you think of this website?"
- "Is my site good?"
- "Give me feedback on [URL]"

## Analysis Dimensions

| # | Dimension | What's Covered |
|---|-----------|---------------|
| 1 | First Impression | 5-second test, clarity, trust signals |
| 2 | Brand Philosophy | Mission, UVP, positioning, voice |
| 3 | Target Audience | Persona inference, copy-audience fit |
| 4 | Frontend | Layout, typography, colors, mobile, accessibility |
| 5 | Copy & Content | Headlines, CTAs, proof elements, storytelling |
| 6 | Conversion Architecture | Funnel clarity, objection handling, friction |
| 7 | SEO Basics | Title tags, headings, meta, internal links |
| 8 | Technical Stack | CMS, frameworks, analytics, integrations |
| 9 | Performance Signals | Images, scripts, load indicators |
| 10 | Competitive Context | Differentiation, market positioning |
| 11 | Scorecard | 1–5 rating per dimension |
| 12 | Priority Recommendations | Top 5 fixes ranked by business impact |

## Calibration by Request Type

The skill automatically adjusts depth based on what you ask:

| Request Type | Sections Used |
|---|---|
| "Review this website" | Full analysis |
| "Audit my landing page" | Design, Copy, Conversion, Recommendations |
| "Is the SEO good?" | SEO + Technical only |
| "Roast my site" | First impression, Brand, Copy, Recommendations |
| "Help me improve conversions" | Copy, Conversion, Recommendations |

## Installation

### Option A — Install as a `.skill` file (Claude.ai)
Download `website-analyzer.skill` and upload it via **Claude.ai → Skills → Install Skill**.

### Option B — Manual install (Claude Code)
```bash
# Clone this repo or download the folder
cp -r website-analyzer ~/.claude/skills/website-analyzer
```

## File Structure

```
website-analyzer/
├── SKILL.md        # Core skill instructions (loaded by Claude)
├── LICENSE.txt     # MIT License
└── README.md       # This file
```

## Design Philosophy

Most website audits focus on aesthetics. This skill is built to analyze websites as **business systems** — connecting every design and content decision back to the goals it's meant to serve. Recommendations are always tied to outcomes, not just best practices.

Built following Anthropic's prompting best practices:
- Structured step-by-step reasoning
- Explicit output format specification
- Evidence-based analysis (fetches actual page content before writing)
- Calibrated depth based on request type

## Author

Built by [Vince](https://builtwithvince.com) — Tech Stack Manager & AI Startup Agency founder based in the Philippines, building AI-powered systems for US-based clients.

## Contributing

Found a dimension that's missing? Have a better way to score conversion architecture?  
PRs and issues are welcome. Please open an issue first to discuss major changes.

## License

MIT — free to use, modify, and distribute with attribution.

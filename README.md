<div align="center">

<h1>Humbleteam</h1>

**Digital product design and AI-engineering studio. We design products for startups and enterprises, and we build - and open-source - AI infrastructure for design teams.**

[humbleteam.com](https://humbleteam.com/) · [AI for design teams](https://humbleteam.com/ai) · [Case studies](https://humbleteam.com/work) · [Blog](https://humbleteam.com/blog) · [LinkedIn](https://www.linkedin.com/company/humbleteam/)

</div>

## Who we are

Humbleteam is a digital product design agency founded in 2017, working from Prague and Dubai, with 80+ digital awards to the name, including 14 Awwwards wins, a Webby, and a Red Dot. We design digital products and brand experiences for startups and enterprises - fintech, healthtech, sports, AI - for clients like Tinder and Acronis. The [case studies](https://humbleteam.com/work) show the range.

Alongside client work we build AI infrastructure for design teams: agents, workflows, and the skills published here. Everything in these repos is distilled from the internal playbooks we run on real projects.

## Open-source skills for design teams

Ten Claude Code skills. Each is plain markdown in the Agent Skills format - it works in Claude Code, Cursor, Codex, or any LLM agent that reads a system prompt.

| Skill | What it does |
|---|---|
| [design-review](https://github.com/humbleteam/design-review) | Structured UX critique: 0-4 score, Before/After/Why fixes, citation per claim |
| [ascii-wireframes](https://github.com/humbleteam/ascii-wireframes) | Three distinct layout hypotheses as ASCII wireframes before any hi-fi work |
| [html-mockup](https://github.com/humbleteam/html-mockup) | Census-first HTML mockups that match a reference screenshot exactly |
| [extract-design-tokens](https://github.com/humbleteam/extract-design-tokens) | URL/screenshot -> named token set as CSS variables + JSON |
| [audit-design-tokens](https://github.com/humbleteam/audit-design-tokens) | Token drift finder: raw hex, off-scale spacing, near-duplicate colors |
| [design-qa](https://github.com/humbleteam/design-qa) | Pre-ship gate: states, contrast, targets, breakpoints, keyboard paths |
| [design-handoff](https://github.com/humbleteam/design-handoff) | Mockup -> dev-ready spec: tokens, states, a11y annotations, open questions |
| [accessibility-audit](https://github.com/humbleteam/accessibility-audit) | WCAG 2.2 audit with success-criterion citations and P0-P2 severity |
| [ux-writing](https://github.com/humbleteam/ux-writing) | Human-sounding interface copy: microcopy rules + AI-tell strip pass |
| [design-brief](https://github.com/humbleteam/design-brief) | Messy inputs -> 5-bullet brief with a gap report for what is missing |

## Install one

```bash
git clone https://github.com/humbleteam/design-review ~/.claude/skills/design-review
```

Swap the repo name for any skill above. Project-scoped instead of personal: clone into `.claude/skills/` inside your repo.

## Work with us

Product design, or AI infrastructure for your design team: start at [humbleteam.com/ai](https://humbleteam.com/ai) or write to [hi@humbleteam.com](mailto:hi@humbleteam.com).

# FreelanceAI.tools — $0 Launch Project

> A free, filterable directory of the best AI tools for freelancers, organized by job type.
> Built in under 40 minutes. Zero cost. Solo founder. Fully automated AI squad.

---

## The Idea

**FreelanceAI.tools** is a curated, filterable directory of free and freemium AI tools
organized by freelancer type — designers, copywriters, video editors, productivity, research, audio.

- **Target audience:** 59M+ freelancers actively searching for AI tools to compete with agencies
- **Search demand:** "best AI tools for freelancers" gets 40K+ monthly searches
- **Gap:** No existing directory built specifically for freelancers by job type

---

## Revenue Model (Day 1)

| Stream | Method | Potential |
|---|---|---|
| Affiliate links | Canva, Copy.ai, Jasper, Runway in every listing | $50–$500/mo passive |
| Gumroad PDF ($9) | "The Freelancer AI Toolkit — 75 Curated Tools" | 10 sales = $90 first week |
| Newsletter sponsorships | Beehiiv at 500+ subscribers | $200–$1,000/mo |
| Buy Me a Coffee | Widget on site footer | $5–$50/mo |

---

## The Stack (All Free)

| Tool | Purpose | URL |
|---|---|---|
| Notion | Directory database + public page | notion.so |
| Super.so | Turn Notion into a real website | super.so |
| Tally.so | Tool submission form | tally.so |
| Gumroad | Sell the $9 PDF upsell | gumroad.com |
| Canva | Logo + social share images | canva.com |
| Beehiiv | Weekly newsletter | beehiiv.com |
| Buy Me a Coffee | Donation widget | buymeacoffee.com |

---

## The AI Squad

| Agent | AI Tool | Role | File |
|---|---|---|---|
| Agent 1 | Perplexity AI (free) | Market Validator | [agents/agent1-researcher.md](agents/agent1-researcher.md) |
| Agent 2 | Claude | Directory Builder | [agents/agent2-builder.md](agents/agent2-builder.md) |
| Agent 3 | ChatGPT (free) | Copywriter | [agents/agent3-copywriter.md](agents/agent3-copywriter.md) |
| Agent 4 | Claude | Launch Commander | [agents/agent4-launcher.md](agents/agent4-launcher.md) |
| Agent 5 | Claude | Strategist + QA | [agents/agent5-strategist.md](agents/agent5-strategist.md) |

---

## Execution Order

```
Step 1 → Open Perplexity   → Run Agent 1 prompt → Save output to outputs/market-validation.md
Step 2 → Open Claude       → Run Agent 2 prompt → Save output to outputs/notion-database.md
Step 3 → Open ChatGPT      → Run Agent 3 prompt → Save output to outputs/launch-copy.md
Step 4 → Open Claude       → Run Agent 4 prompt → Save output to outputs/launch-checklist.md
Step 5 → Open Claude       → Paste all 4 outputs → Run Agent 5 → Save to outputs/final-brief.md
Step 6 → Execute final-brief.md — you are live
```

---

## Outputs Tracker

| File | Status | Agent |
|---|---|---|
| [outputs/market-validation.md](outputs/market-validation.md) | ⬜ Pending | Agent 1 |
| [outputs/notion-database.md](outputs/notion-database.md) | ⬜ Pending | Agent 2 |
| [outputs/launch-copy.md](outputs/launch-copy.md) | ⬜ Pending | Agent 3 |
| [outputs/launch-checklist.md](outputs/launch-checklist.md) | ⬜ Pending | Agent 4 |
| [outputs/final-brief.md](outputs/final-brief.md) | ⬜ Pending | Agent 5 |

> Update status to ✅ Done as you complete each step.

---

## Launch Target

- **Day 1:** Site live, affiliate links active, $9 PDF on Gumroad
- **Day 1:** Reddit post in r/freelance, r/copywriting, r/graphic_design
- **Week 1:** 100+ visitors, first affiliate click, first Gumroad sale
- **Month 1:** 500 newsletter subscribers, first sponsorship pitch
- **Month 3:** $500–$1,200/mo recurring

---

## Repository Structure

```
freelanceai-tools-launch/
├── README.md                    ← You are here — master brief
├── agents/
│   ├── agent1-researcher.md     ← Perplexity prompt
│   ├── agent2-builder.md        ← Claude prompt
│   ├── agent3-copywriter.md     ← ChatGPT prompt
│   ├── agent4-launcher.md       ← Claude prompt
│   └── agent5-strategist.md     ← Claude prompt
├── outputs/
│   ├── market-validation.md     ← Paste Agent 1 output here
│   ├── notion-database.md       ← Paste Agent 2 output here
│   ├── launch-copy.md           ← Paste Agent 3 output here
│   ├── launch-checklist.md      ← Paste Agent 4 output here
│   └── final-brief.md           ← Paste Agent 5 output here
└── assets/
    └── logo.png                 ← Export from Canva and drop here
```

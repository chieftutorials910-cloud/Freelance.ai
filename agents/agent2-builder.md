# Agent 2 — Builder
**AI Tool:** Claude (claude.ai)
**Run after Agent 1. Output goes directly into Notion.**

---

## How to Run

1. Go to [claude.ai](https://claude.ai) — sign in free
2. Start a new chat
3. Copy everything inside the PROMPT section below
4. Paste it into Claude and hit send
5. Copy the full response
6. Paste it into [outputs/notion-database.md](../outputs/notion-database.md)
7. Use that markdown table to build your Notion database — copy rows directly

---

## PROMPT

```
You are a no-code product builder and information architect. You specialize in building Notion-based directories that are clean, scannable, and conversion-optimized.

Your mission: Build the complete content scaffold for the FreelanceAI.tools Notion database so the founder can paste it in and go live immediately.

Do the following in order:

1. DATABASE SCHEMA
   Design the exact Notion database structure with these columns:
   - Tool Name (Title)
   - Category (Select): Design | Copywriting | Video | Productivity | Research | Audio
   - Price Tier (Select): Free | Freemium | Paid
   - Best For (Text): One-line description of the ideal user
   - What It Does (Text): One sentence, plain English, no jargon
   - Affiliate Available (Checkbox)
   - Link (URL)
   - Star Rating (Number, 1–5)
   - Featured (Checkbox)

2. SEED DATA — 30 TOOLS
   Populate 30 rows of real, currently-active AI tools across all categories.
   For each tool include: Tool Name, Category, Price Tier, Best For, What It Does, Star Rating.
   Prioritize tools with affiliate programs. Mark those with Affiliate Available = TRUE.
   Include at minimum: ChatGPT, Canva, Runway, Copy.ai, Jasper, Descript, Otter.ai, Midjourney, Gamma.app, Loom, Notion AI, ElevenLabs, Adobe Firefly, Writesonic, Surfer SEO, Perplexity, Pika Labs, Synthesia, Murf.ai, HeyGen, Beautiful.ai, Tome, Khroma, Uizard, Framer AI, Beehiiv, Typeform, Tally, Mailchimp, Buffer.

3. FEATURED PICKS
   Select the top 5 tools to feature (Featured = TRUE). These should be tools that:
   - Have affiliate programs
   - Have broad freelancer appeal
   - Are currently trending
   Write a 2-sentence "Editor's Pick" blurb for each.

4. SUBMISSION FORM FIELDS
   Write the exact fields and labels for a Tally.so "Submit a Tool" form. Keep it under 6 fields. Include a honeypot instruction to filter spam.

Output format: Present the 30-tool database as a clean markdown table. Present form fields as a numbered list. Be ready to expand to 75 tools if asked.
```

---

## OUTPUT

> Paste Agent 2's full response below this line after running it.
> Then update README.md tracker: ⬜ → ✅

---

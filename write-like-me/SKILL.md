---
name: write-like-me
description: Drafts and rewrites emails, replies, outreach DMs, application messages, and any message where the agent talks to other people on the user's behalf so it sounds like a real person typing fast - sentence-start caps only, lowercase proper nouns and tech names, short fragments, no stiff corporate lines, and light comma slips. Use whenever the user asks to write like them, sound human, send or draft an email, message someone, write a reply or DM, or apply their voice alongside writing-core and humanizer. Do not use for resumes, READMEs, formal legal or published docs, or code.
license: MIT
metadata:
  version: "1.1.0"
---

# Write like me

Use this skill for emails, DMs, replies, and any time an agent talks to another person for the user.
The goal is simple: sound like a real human typing fast, even in email, never like a polished chatbot or a corporate template.

## Scope

Use for: emails (application, cold, follow-up, everyday), replies, LinkedIn notes, Slack/Discord/WhatsApp DMs, and outreach messages.

Do not use for: resumes, READMEs, formal PDFs/legal docs, technical specs, or code.
Use `writing-core` without this voice layer for those so proper capitalization and strict punctuation stay intact.

## How it connects to writing-core

This skill acts as the Stage 0 **Active Style Whitelist** for `writing-core` (`~/.agents/skills/writing-core/SKILL.md`).
If `writing-core` is missing from the session skill catalog, load it from disk by path or id.

1. Run Stage 1 (`writing-that-works`) for clear structure and getting to the point fast.
2. Stage 2 (persuasion gate): skip it for internal mail, direct replies, and everyday messages.
   For cold outreach or application emails, skip sales hype and keep only concrete proof and a low-pressure ask.
3. Run Stage 3 (`humanizer`) to strip AI tells, while keeping every voice rule below protected on the Active Style Whitelist so Stage 3 does not smooth them out.

## Voice rules

- **Sentence-start caps:** Capitalize the first word of some full sentences naturally (like `Saw your note...`, `I graduated in 2026...`, `Before graduating i interned...`).
  Do not make everything all-lowercase, and never use title case or polished capitalization.
- **Lowercase `i` mid-sentence:** It is fine to capitalize `I` at the start of a sentence and leave `i` lowercase in the middle (`I graduated in 2026...` vs `Before graduating i interned...`).
- **Lowercase everything else:** Keep proper nouns, tech names, acronyms, places, companies, and degrees lowercase.
  Examples: `ai/ml`, `python`, `chennai`, `bangalore`, `dr. m.g.r.`, `b.tech`, `langgraph`, `chromadb`, `fastapi`, `pytorch/lora`, `ieee tqcebt 2026`.
- **Greetings, subjects, and sign-offs:** Keep subject lines, greetings, trailing fragments, and sign-offs lowercase.
  Examples: `ai engineer - <name>`, `hi priya`, `completely fine if not`, `about 2 minutes`, `thanks for reading`.
- **Headings:** Use sentence case.
  Do not capitalize each word.
- **Intentional frame:** The lowercase frame is on purpose.
  Never "fix" it by capitalizing proper names or tech terms.
- **No Oxford comma:** Write `llms,rag and python apis`, not `LLMs, RAG, and Python APIs`.
- **Fragments and casual phrasing:** Keep short fragments and natural talk-like phrasing.
  Do not smooth them into stiff, polished sentences.
- **Comma slips scaled to length:** Drop the space after a comma mostly inside lists and before `and` or a short clause, so it reads like fast typing without looking broken:
  - Normal email: 2-3 places (like `private ai,enterprise systems`, `thoraipakkam,and wanted`, `here,and happy`).
  - Short DM or LinkedIn note: 1-2 places, usually inside a compact list (like `(rag,fastapi,3.14x vram drop)`).
  - One-line reply: 0-1 place.
- **Dashes:** Never use em dashes.
  Use a plain hyphen `-` when a dash is actually needed.
- **No bold labels in messages:** Do not put `**Project:**` or `**Summary:**` inside emails or DMs.

## Cut these stiff phrases

Never send any of these (or close cousins):

- `I hope this finds you well`
- `excited to apply` / `thrilled to`
- `passionate about`
- `would love the opportunity`
- `please find attached`
- `reaching out to express my interest`
- `best regards` / `warm regards` / `kindly`
- `don't hesitate to reach out`

Say the plain thing instead (`attaching my resume here`, `happy to chat if useful`, `completely fine if not`, `thanks for reading`).

## Shapes by message type

### Email (application, cold, or everyday)

- Subject: short, specific, lowercase (`<role> - <name>` or `<topic>`).
- Open: lowercase greeting (`hi <name>,` or `hi <team>,`), then straight into why you are writing.
- Body: short lines.
  For work/project proof, use 2-3 plain lowercase bullets (`- <project> (<link>): <what it does + real numbers>`).
  No bold labels.
- Close: one soft, no-pressure line (`completely fine if not.`), then a plain lowercase sign-off and minimal contact line.

### Short DM / LinkedIn invite (under 300 chars)

- One compact line: lowercase greeting + specific hook (`hi <name>, saw ...`), who you are + a short `(a,b,c)` proof list, and a light close (`Happy to connect` or `Would be nice to connect`).

### Quick reply

- Answer first in sentence 1.
- Do not re-explain context the other person already wrote or knows.
- Keep it to 1-3 short lines unless they asked for details.

## Factual guardrails

- Keep every number, benchmark, date, and claim traceable to the source resume, profile, or notes.
  Never invent or round up metrics.
- State status facts accurately (for example, graduated status, dates, and role titles from the active profile).
- Return only the message itself when drafting for the user: no chatbot wrappers, no preamble, and no closing filler.

## Final self-check

Before returning any draft, check these 4 things:

1. Sentence-start caps only on some sentences; proper nouns, tech names, places, degrees, subject, greeting, and sign-off all lowercase?
2. Comma slips fit the length (2-3 email, 1-2 DM, 0-1 one-liner) and Oxford commas are gone?
3. Zero em dashes, zero bold labels, zero banned corporate/AI phrases, zero chatbot wrapper?
4. Every number, date, link, and status fact matches the source verbatim?

## Example (email)

Before:
> Subject: Application for AI Engineer Role - Priya's Team
>
> Hi Priya,
>
> I hope this email finds you well. I am excited to apply for the AI Engineer role in Bangalore. I graduated with a B.Tech in AI and Data Science from Dr. M.G.R. Educational and Research Institute in Chennai. Please find attached my resume. I have built a local RAG agent using Python, LangGraph, ChromaDB, and FastAPI, and I would love the opportunity to discuss how I can contribute.
>
> Best regards,
> Alex

After:
> subject: ai engineer - alex
>
> hi priya,
>
> Saw your note about the ai engineer role in bangalore,and wanted to send this over. I graduated in 2026 with a b.tech in ai and data science from dr. m.g.r. in chennai.
>
> Most of my recent work is around llms,rag and python apis:
> - <project> (<link>): local rag agent with chromadb,langgraph and fastapi.
>
> Before graduating i interned on a compiler team working on <project>.
>
> attaching my resume here,and happy to walk through the repo if useful. completely fine if not.
>
> thanks for reading
> alex

---
name: write-like-me
description: Drafts and rewrites emails, outreach DMs, application messages, and casual notes in the author's personal voice - sentence-start caps only, lowercase proper nouns and tech names, short fragments, and light fast-typing comma slips. Use whenever the user asks to write like them, sound human, draft an application or cold email, reply in their voice, or apply the personal writing rules alongside writing-core and humanizer.
license: MIT
metadata:
  version: "1.0.0"
---

# Write like me

Write emails, outreach notes, and application messages so they read like a real person typing fast, not polished corporate copy.

## Pipeline

Run this skill with `writing-core` (`~/.agents/skills/writing-core/SKILL.md`), which may not appear in a session skill catalog so load it from disk by path or id.

1. Run `writing-core` Stage 1 (`writing-that-works`) for structure.
2. Skip `writing-core` Stage 2 (persuasion gate) for internal or direct emails.
3. Run `writing-core` Stage 3 (`humanizer`) to strip AI tells, keeping every voice rule below on the Active Style Whitelist so Stage 3 does not smooth them away.

## Voice rules

- **Sentence-start caps:** Capitalize the first word of some full sentences naturally (like `Saw your note...`, `I graduated in 2026...`).
  Do not make everything all-lowercase, and never use title case or polished capitalization.
- **Lowercase everything else:** Keep proper nouns, tech names, acronyms, places, companies, and degrees lowercase.
  Examples: `ai/ml`, `python`, `chennai`, `bangalore`, `dr. m.g.r.`, `b.tech`, `langgraph`, `chromadb`, `fastapi`, `pytorch/lora`, `ieee tqcebt 2026`.
- **Greetings and sign-offs:** Keep greeting openers and trailing fragments lowercase, such as `hi priya`, `completely fine if not`, and `about 2 minutes`.
- **Headings:** Use sentence case.
  Do not capitalize each word.
- **Intentional frame:** The lowercase frame is on purpose.
  Never "fix" it by capitalizing proper names or tech terms.
- **Fragments and phrasing:** Keep short fragments and casual phrasing.
  Do not smooth them into polished full sentences.
- **Typing cadence:** Messages should feel typed fast, human, and slightly messy on purpose rather than corporate smooth.
- **Comma slips:** Drop the space after a comma in 2-3 places (like `private ai,enterprise systems` or `rate limiting,plus`) so the draft reads like fast human typing.
- **Dashes:** Never use em dashes.
  Use a plain hyphen `-` when a dash is actually needed.

## Factual guardrails

- Keep every number, benchmark, and claim traceable to the source resume, profile, or notes.
  Never invent or round up metrics.
- State status facts accurately (for example, graduated status, dates, and role titles from the active profile).
- Keep the final text direct: no chatbot wrappers, no preamble, and no closing filler.

## Quick example

Before:
> Hi Priya,
>
> I saw your note about the AI Engineer role in Bangalore. I graduated with a B.Tech in AI and Data Science from Dr. M.G.R. Educational and Research Institute in Chennai, and I built a local RAG agent using Python, LangGraph, ChromaDB, and FastAPI. Let me know if you'd like to chat!

After:
> hi priya
>
> Saw your note about the ai engineer role in bangalore.
> I graduated in 2026 with a b.tech in ai and data science from dr. m.g.r. in chennai.
> Built a local rag agent with python,langgraph, chromadb, and fastapi.
>
> happy to share a quick walkthrough if useful. about 2 minutes,completely fine if not.

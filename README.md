# agent-skills

Skills I built, one folder each.
Copy a folder into your agent's skills directory and the agent loads it from its `SKILL.md`.

## Skills

| Skill | What it does |
| --- | --- |
| [call-it](call-it/SKILL.md) | Generates memorable, durable names for products, repos, CLIs, and tools using Watkins' SMILE and SCRATCH filters and Altman's tactile naming heuristics without AI naming slop. |
| [glint](glint/SKILL.md) | Applies a minimal, Apple-calibrated design system for app icons, geometric mascots, Liquid Glass mobile UI, iOS 26/27 redesigns, typography, and showcase boards. |
| [microinteractions](microinteractions/SKILL.md) | Builds restrained, tactile UI microinteractions with exact physical timing curves, zero layout shift, accessibility guardrails, and shadcn install commands. |
| [svg-motion-comic](svg-motion-comic/SKILL.md) | Converts multi-panel comic SVGs, manga pages, and storyboards into animated vertical motion videos (9:16 MP4) with camera choreography, bubble pops, and synthesized audio. |
| [ui-geist-pixel](ui-geist-pixel/SKILL.md) | Builds interfaces with a terminal-tool aesthetic: sharp monochrome, pixel-display headings, 24px pixel icons, one accent color. |
| [ux-design](ux-design/SKILL.md) | Applies 20 cognitive and UX laws to layouts, navigation, forms, and dashboards to reduce effort and mistakes. |
| [website-clarity](website-clarity/SKILL.md) | Builds or audits landing pages through an anti-slop 4-step pipeline: clarity and writing-core for copy, stitch-design-taste for visual tokens, modern-web-guidance for standards, and interaction-design for tactile polish. |
| [write-like-me](write-like-me/SKILL.md) | Drafts emails, replies, outreach DMs, and agent-sent messages in a fast-typed human voice: sentence-start caps only, lowercase names and tech terms, no stiff corporate phrases, and length-scaled comma slips. |
| [writing-core](writing-core/SKILL.md) | Chains voice DNA distillation, structure (business and dev formats), commercial persuasion, and AI-tell removal with style-whitelist protection to draft copy that sounds like a human builder. |
| [writing-that-works](writing-that-works/SKILL.md) | Drafts and edits business prose so the reader knows what to do, by when, and why. Merges Thompson's clarity rules, Roman and Raphaelson's effectiveness rules, and Ogilvy's persuasion rules into one file. |

## Install

Copy the skill folder into your agent's skills directory:

```
~/.agents/skills/<skill-name>/
```

The directory name varies by agent.
Each folder holds one `SKILL.md`, and its frontmatter gives the skill a name and a description of when to use it.
That description is what the agent reads to decide whether to load the rest.

## Related

- [ats-resume-creation-skill](https://github.com/barryallen16/ats-resume-creation-skill) is a separate agent skill.
It writes ATS-friendly software engineer resumes as real `.docx` and `.pdf` files, tailored to a job description, and keeps a persistent candidate profile that grows across sessions, tracks every application, and flags duplicates for the same company and role.

## Archive

`archive/` holds two of the source files that `writing-that-works` merged from: `write_skill.md` (Roman and Raphaelson) and `ogilvy_skill.md` (Ogilvy).
They are kept for reference and are not installed as skills.

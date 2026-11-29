---
name: writing-portfolio-content
description: Use when adding or changing any text, number, link, date, company or project detail on the site, editing src/content/portfolio.ts, or writing UI labels, buttons, alt text, meta tags or demo sample data.
---

# Writing portfolio content

## Overview

Every word and number on the site comes from `src/content/portfolio.ts`. Every claim must be one Mohini can defend in an interview.

## Rules

- Copy lives only in `portfolio.ts`. Components import it and never hard-code text.
- Never invent stats, testimonials, companies, dates or links. If something is missing, ask Mohini, or leave a `TODO(mohini)` and list it in the step summary.
- Numbers match her current resume, or a newer answer recorded in `docs/11-open-questions.md`.
- Sample data in demos (PR numbers, bundle sizes, providers A, B and C) has a visible sample-data note.

## Under NDA: never write these anywhere

Not in code, docs, commits, PR bodies or chat summaries:

- the real name of a work UI, a work project or a work repo, at any company where Mohini worked
- the real names of video SDKs, internal tools or clients

Use generic names, such as "the video SDK package" and "the chat SDK package". Never imitate a real company's UI.

Her side projects in `portfolio.ts` (for example Unikaksha) are not related to any company, so their names stay.

If you are not sure that a detail is safe to share, stop the task. Ask Mohini one clear question. Do not write the detail anywhere until she answers.

## UI text style

- Sentence case. Plain, friendly English.
- Buttons start with a verb: "Download resume", not "Resume download".
- No exclamation marks, no emoji, no "successfully", no "please".
- Reuse an existing label (doc 05 panel labels, `ui` in `portfolio.ts`) before you write a new one.

## When a fact is unclear

Ask Mohini with AskUserQuestion. Record her answer in the Answer column of doc 11, with the date.

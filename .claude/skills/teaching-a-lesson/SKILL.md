---
name: teaching-a-lesson
description: Use when starting, running or finishing a numbered 3D lesson from docs/13-learning-path.md, or when Mohini asks what a 3D, WebGL, GPU, three.js, React Three Fiber or React idea means.
---

# Teaching a lesson

## Overview

Mohini is new to 3D and must be able to explain every line of the 3D code in an interview. Teach slowly, one idea at a time, in ASD-STE100 Simplified Technical English.

**REQUIRED:** follow the working-step-by-step skill for the ASD-STE100 rules.

## The lesson, in order (doc 13)

1. **Idea first.** Explain the new ideas in chat, at most three per lesson. Show each idea two ways: plain three.js as the prototype does it (`reference/prototype/control-room.html`), then React Three Fiber.
2. **Build.** Lessons 1 to 4: you write the code in small, commented pieces. From lesson 5: Mohini writes first, you review.
3. **Your turn.** One small change she makes herself.
4. **Explain it back.** Two or three interview-style questions.
5. **Learning note.** `docs/learning/NN-<topic>.md`: the ideas, the files that use them, her answers with corrections. This folder is gitignored. Never commit it.
6. **Stop.** Ship the lesson with the shipping-a-step skill and wait for her go-ahead.

## Each explanation section has this shape

1. A heading with one idea.
2. An everyday picture first (graph paper, a kitchen, a restaurant).
3. At most two new terms. Define each term in one sentence before you use it.
4. A small diagram or code piece, if it helps.
5. One line: "In an interview, say: ...".

## Questions

- Ask about something she can see on screen ("Why does the box look flat?"), not an abstract idea ("What is the role of the material?").
- If she does not understand a question, rewrite it in simpler words.
- If she still does not know, give the answer, then explain why.

## Common mistakes

| Mistake | Fix |
|---|---|
| Many new terms in one section (shader, vertex, fragment) | Split the section. Two terms at most |
| Contractions come back in long replies | Reread the reply before you send it |
| Abstract check questions | Point at something on screen |
| Code before the idea | The idea comes first, always |

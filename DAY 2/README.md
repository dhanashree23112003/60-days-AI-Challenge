# 🧠 Day 2 — What Is Prompt Engineering

> *The skill of talking to AI effectively.*

![Day](https://img.shields.io/badge/Day-02-8B5E3C?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Beginner-C9A36A?style=for-the-badge)
![Time](https://img.shields.io/badge/Time-30%20min-D9C7A3?style=for-the-badge)
![Challenge](https://img.shields.io/badge/ABTalks-60%20Day%20Claude%20Challenge-3B2F2F?style=for-the-badge)

---

## 📌 Overview

Prompt engineering is the skill of writing **structured, specific prompts** to get more
accurate, expert-level outputs from AI. The same model can return a thin, generic answer
or a polished, professional one. The deciding factor is how you ask.

Just like *Googling well* used to be a skill, **prompting well** is now a core tech skill.

---

## 🎯 What I Worked On

I ran the **same topic** through two very different prompts and compared the results.

### 🥱 Lazy Prompt

```text
Create an image explaining Prompt Engineering
```

### ⚙️ Engineered Prompt

```text
You're an instructional designer creating a single, engaging image that explains Prompt Engineering to beginners.
 Provide a concise visual that covers: - What prompt engineering is and why it matters - Core techniques (role/context, specificity, constraints, guidance, and format) - A simple before/after example of a vague prompt vs. a well-crafted prompt - Quick tips for effective prompts (keep it clear, define scope, specify output, request structure) - A minimal glossary of key terms  Deliver a single-image layout concept with: - A clear title and color theme - 3-4 labeled sections or panels - Short captions (1–2 sentences each) - One example prompt pair (before/after) in readable font Assume the reader has basic familiarity with LLMs. No coding required.
```

---

## 🔍 Lazy vs Engineered: The Difference

| Aspect            | 🥱 Lazy Prompt              | ⚙️ Engineered Prompt                 |
| ----------------- | --------------------------- | ------------------------------------ |
| **Output type**   | Flowchart-style text only   | Actual image, built to spec          |
| **Structure**     | None                        | Clean sections, examples, layout     |
| **Detail**        | Generic, surface-level      | Specific colors, format, and content |
| **Usefulness**    | Mediocre                    | LinkedIn-ready, professional         |

---

## 💡 Three Key Takeaways

1. **The lazy prompt did not produce an image.** It only returned a flowchart-style
   explanation. A vague request leaves the AI to guess, so it defaulted to the simplest
   possible interpretation.

2. **The engineered prompt produced an actual image, built to spec**, because the prompt
   defined the format, colors, layout, and content up front. *Detail in, detail out.*

3. **Basic prompts generate mediocre results.** Output quality tracks input quality almost
   one to one. If you want an expert answer, you have to ask like an expert.

4. **You have to specify the output file type.** When I did not state a format, the AI
   returned an **SVG** instead of a normal image. Adding an explicit constraint (for
   example, *"create only an image, not an SVG"*) is what gets you the file type you
   actually want. Be specific about the format, not just the content.

---

## 📚 Resources

- [promptingguide.ai](https://www.promptingguide.ai/)
- [docs.anthropic.com](https://docs.anthropic.com/)
- [anthropic.com/claude](https://www.anthropic.com/claude)

---

<div align="center">

**Part of the [ABTalks 60-Day Claude Challenge](https://claude.ai)** 

`#60DayClaudeChallenge`

</div>

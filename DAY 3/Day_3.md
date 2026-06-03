# 🎭 Day 3 — Role-Based Prompting

> *Turn Claude into any expert you need.*

![Day](https://img.shields.io/badge/Day-03-8B5E3C?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Beginner-C9A36A?style=for-the-badge)
![Time](https://img.shields.io/badge/Time-35%20min-D9C7A3?style=for-the-badge)
![Challenge](https://img.shields.io/badge/ABTalks-60%20Day%20Claude%20Challenge-3B2F2F?style=for-the-badge)

---

## 📌 Overview

**Role-Based Prompting** means assigning Claude a specific persona *before* asking your
question. Instead of a generic, average answer, you get a response written from the
perspective of a domain expert. The same question, asked through a different role,
produces a different style of thinking, different priorities, and different advice.

---

## 🎯 The Experiment

I asked the **exact same question** three ways: with no role, then as a Founder, then as a
Developer.

**The question:** *Should I build my AI side project as a web app or a mobile app first?*

### 1️⃣ No Role (Baseline)

```text
Should I build my AI side project as a web app or a mobile app first?
```

A solid but generic answer: it laid out the usual tradeoffs (reach, cost, platform
features) without committing strongly to my situation.

### 2️⃣ Founder Persona

```text
You are an experienced startup founder who has shipped multiple products and raised
funding. Answer from that perspective.

Should I build my AI side project as a web app or a mobile app first?
```

Reasoned from **validation and friction**: ship the thing with the least friction, iterate
fast, and don't waste time on app-store cycles before you know people actually want it.
*"Mobile is procrastination dressed up as product work."*

### 3️⃣ Developer Persona

```text
You are a senior software engineer. Answer from that perspective.

Should I build my AI side project as a web app or a mobile app first?
```

Reasoned from **the stack and the architecture**: the AI logic lives server-side
regardless of client, almost all AI apps call an inference API anyway, and going mobile
first means building platform scaffolding before you know the core thing works.

---

## 🔍 Without Role vs With Role

| Aspect          | ❌ No Role               | ✅ Role Assigned                          |
| --------------- | ----------------------- | ----------------------------------------- |
| **Tone**        | Neutral, balanced       | Opinionated, expert voice                 |
| **Reasoning**   | Lists generic tradeoffs | Argues from a real professional lens      |
| **Specificity** | Hedged                  | Committed, with a clear verdict           |
| **Usefulness**  | Okay starting point     | Decision-ready advice you can act on      |

---

## 💡 Key Takeaways

1. **A role changes the *reasoning*, not just the wording.** Both the Founder and the
   Developer reached the *same verdict* (build web first), but for completely different
   reasons: one argued from market validation, the other from technical leverage. Seeing
   one conclusion supported by two independent expert lenses made the answer far more
   convincing than the no-role version.

2. **Role prompts kill the hedging.** The generic answer balanced both sides politely. The
   persona answers committed to a clear recommendation, which is what you actually need
   when making a decision.

3. **Personas let you "consult a panel" for free.** Asking the same question as a Founder,
   a Developer, a PM, or a Marketer is like getting multiple professional second opinions
   on one problem, instantly.

---

## 🧩 Tool of the Day: Claude Usage Counter

Installed the **Claude Usage Counter** Chrome extension and explored its interface. After
reloading Claude.ai (the popup needs the page authorized to inject stats), it correctly
displayed live usage:

- **Session (5h):** 4% used, 2h 26m remaining
- **Weekly:** 7% used, 4d 13h remaining
- **Sonnet Weekly:** 6% used

> Note: on first load the extension threw a `getAllCookieStores` error and showed no data.
> A page reload + authorizing it on claude.ai fixed it.

*(See screenshots in this folder.)*

---

## 📚 Resources

- [GeeksforGeeks: Role-Based Prompting](https://www.geeksforgeeks.org/artificial-intelligence/role-based-prompting/)
- [Learn Prompting: Role Prompting](https://learnprompting.org/docs/advanced/zero_shot/role_prompting)
- [docs.anthropic.com](https://docs.anthropic.com/)

---

<div align="center">

**Part of the ABTalks 60-Day Claude Challenge**

`#60DayClaudeChallenge`

</div>
# Example Walkthrough: Article Forge in Action

This document demonstrates the full workflow using a sample article about engineering management.

---

## The Idea

**Initial thought:** "I want to write about why new engineering managers struggle"

Let's walk through how Article Forge transforms this into a high-quality article.

---

## Phase 1: Strategy (`/strategize`)

### Initial Prompt
```
/strategize "Why most engineering managers fail in their first year"
```

### Strategist Interview

**Strategist:** "Good topic. Let me understand your angle.

Who specifically is this for? New managers who just got promoted, or senior leaders hiring managers, or ICs considering the switch?"

**Author:** "New managers, specifically ones promoted from IC roles in the past 6 months."

**Strategist:** "What's YOUR perspective? Have you failed as a manager? Succeeded? Coached others?"

**Author:** "I've been a manager for 5 years, coached about 20 new managers, seen the same patterns repeatedly."

**Strategist:** "When you say 'fail' - fail at what? Delivery? Team happiness? Getting fired?"

**Author:** "Lose their team's trust, burn out, or get moved back to IC within 18 months."

### Generated Brief (Summary)

```markdown
## Core Definition
Topic: Common failure patterns in new engineering managers
Angle: Pattern recognition from coaching 20+ new managers
Takeaway: These failures are predictable and preventable

## Audience
Primary: Engineering ICs promoted to management in past 6 months
State before: Anxious, uncertain, making mistakes they don't recognize
State after: Aware of patterns, equipped with specific practices

## Objectives
1. Help new managers recognize failure patterns early
2. Provide specific, actionable practices to avoid each pattern
3. Normalize the struggle without being discouraging
```

---

## Phase 2: Research (`/research`)

### Key Research Gathered

**Verified Statistics:**
- Google Project Oxygen findings on manager behaviors (source: re:Work, 9/10)
- Gallup engagement data on manager impact (source: State of Workplace, 8/10)

**Cautionary Note:**
- "70% of managers fail" - common claim, original source unclear, decided to hedge

**Perspectives Found:**
- Supporting: Lara Hogan's management transition research
- Counter: Some argue "failure" is natural learning, not problem

**Examples Collected:**
- Specific 1:1 conversation patterns (from author experience)
- Delegation failure scenario (composite from coaching)

---

## Phase 3: Draft (`/draft`)

### Structure Designed

```
1. Opening: 3 AM realization you've lost your team's trust (hook)
2. The Competence Trap: Why IC skills don't transfer
3. Pattern 1: The Delegation Death Spiral
4. Pattern 2: The Feedback Avoidance Loop
5. Pattern 3: The "I'll Just Do It Myself" Trap
6. Breaking the Patterns: Specific Practices
7. Closing: Permission to struggle + call to action
```

### Draft v1 Created

2,400 words, all sections complete, ready for challenge.

---

## Phase 4: Challenge (`/challenge`)

### Party Mode Session

**Critic:**
> "Paragraph 3: 'revolutionary approach to management' - this is empty. What's revolutionary about it? Also, your '70%' claim has no citation. I let a lot slide but this is too specific to be unsourced."

**Expert:**
> "The 1:1 section is accurate but misses psychological safety as a prerequisite. Teams without it will experience your questions as interrogation. Add this context."

**Educator:**
> "You use 'radical candor' without definition. Your audience—new managers—may not know this term. Define it or use plain language."

**Reader:**
> "Section 4 lost me. Too much theory before the practical advice. I came for 'how not to fail' and I'm getting a lecture. Move the actionable content earlier."

**Verifier:**
> "Found 23 claims. 19 verified. The Netflix claim is wrong—they do have 1:1s. Fix or remove."

### Challenge Report Summary

**Critical (must fix):**
1. Remove/fix Netflix claim (factually wrong)
2. Add psychological safety prerequisite
3. Source or hedge the 70% claim

**Strong recommendations:**
1. Define 'radical candor'
2. Restructure Section 4 for earlier action
3. Strengthen the ending

---

## Phase 5: Revision

### Changes Made

1. ✅ Removed Netflix claim entirely
2. ✅ Added psychological safety paragraph to 1:1 section
3. ✅ Changed "70% fail" to "research suggests many new managers struggle"
4. ✅ Added brief radical candor definition
5. ✅ Restructured Section 4: practical first, theory as context
6. ✅ Rewrote ending with specific call to action

### Draft v2 Complete

2,600 words, all critical issues addressed.

---

## Phase 6: Polish (`/polish`)

### Issues Fixed

**Bullet-point syndrome:**
- Converted Section 3's 8-bullet list into narrative prose
- Added connecting tissue between points

**Transitions:**
- Added bridge between feedback and delegation sections
- Smoothed Section 4 opening

**Pacing:**
- Broke up 400-word paragraph in Section 5
- Added white space around key quotes

**Ending:**
- Replaced weak "be patient" with specific next action

### Draft v3 Complete

2,847 words, flows well, engaging throughout.

---

## Phase 7: Verify (`/verify`)

### Verification Results

| Claims | Status |
|--------|--------|
| Verified (✅) | 21 |
| Needs hedge (⚠️) | 2 |
| Failed (❌) | 0 |

**Final fixes:**
- Added "typically" to one claim
- Noted one stat is from 2022 (still recent)

**Verdict:** Approved for publication

---

## Phase 8: Publish (`/publish`)

### Generated Assets

**Final article:** `final/article.md`
- 2,847 words
- 12 min read
- Clean markdown

**Metadata:**
```yaml
title: "Why Engineering Managers Fail in Their First Year"
subtitle: "The patterns I've seen coaching 20+ new managers"
author: "[Author Name]"
date: "2025-01-28"
tags: [management, leadership, engineering, career]
excerpt: "The skills that made you a great engineer can make you a terrible manager. Here's what actually goes wrong."
reading_time: "12 min"
```

**Social assets:**
- Twitter: "The skills that made you a great engineer can make you a terrible manager. Here's what actually goes wrong in that first year—and how to avoid it. 🧵"
- LinkedIn: Full intro paragraph for sharing

---

## Metrics & Learnings

### Process Metrics

| Phase | Time | Notes |
|-------|------|-------|
| Strategy | 30 min | Clear angle from start |
| Research | 45 min | Good existing sources |
| Draft | 90 min | Assisted mode |
| Challenge | 20 min | Party Mode session |
| Revision | 60 min | Addressed feedback |
| Polish | 30 min | Minor flow fixes |
| Verify | 15 min | Mostly clean |
| Publish | 10 min | Asset generation |
| **Total** | **~5 hours** | Across 2 sessions |

### What Worked

1. **Critic caught the Netflix error** - Would have been embarrassing
2. **Expert's psychological safety addition** - Made the advice actually work
3. **Reader's Section 4 restructure** - Much more engaging now

### What to Improve Next Time

1. **Research phase** - Spend more time finding original sources
2. **Draft mode** - Try collaborative mode instead of assisted
3. **Verification** - Do light verify earlier, not just at end

---

## Final Article Excerpt

> It's 3 AM and you're staring at your laptop, trying to figure out how a project you "delegated" went so wrong. Your best engineer handed in something that missed the point entirely. You're exhausted, frustrated, and facing a deadline in 36 hours.
>
> Welcome to management.
>
> Six months ago, you were a great engineer. You shipped code, solved problems, earned respect. Then someone had the bright idea to promote you. Now you're responsible for people who don't seem to understand what you want, a calendar full of meetings that accomplish nothing, and a growing suspicion that you've made a terrible career mistake.
>
> Here's what I've learned coaching twenty-plus new managers through this transition: the failure patterns are predictable. And if you can recognize them early, you can avoid becoming another casualty of the IC-to-manager jump.

---

## Try It Yourself

1. Fork this repository
2. Run `/strategize "your article idea"`
3. Follow the workflow
4. Let the agents challenge your thinking
5. Ship quality content

The agents are tough. They're supposed to be. Better to have them catch your mistakes than your audience.

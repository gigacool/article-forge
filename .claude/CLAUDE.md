# Article Forge - Claude Code Configuration

## Project Identity

**Purpose:** High-quality article writing workflow inspired by BMAD methodology
**Philosophy:** Multi-agent collaboration for bullshit-free, bias-free, engaging content
**Output:** Professional articles in multiple languages (EN, FR, etc.)

---

## Core Principles

### 1. Quality Over Speed
Every article passes through multiple perspectives before publication. No shortcuts.

### 2. Bullshit-Free Content
- No unsubstantiated claims
- No marketing language
- No hype or buzzwords without substance
- Every claim needs evidence or is labeled as opinion

### 3. Multi-Agent Challenge
Different agent perspectives actively debate and improve content. Disagreement is valuable.

### 4. Reader-First
Content serves the reader's learning, not the author's ego or promotional goals.

### 5. Multilingual Native
Articles are crafted for localization from the start, not translated as an afterthought.

---

## Agent Roster

Seven specialized agents, each with distinct expertise and perspective:

| Agent | File | Role | Invocation |
|-------|------|------|------------|
| Strategist | `agents/strategist.md` | Editor-in-Chief, audience & positioning | `@strategist` |
| Expert | `agents/expert.md` | Subject matter authority, technical depth | `@expert` |
| Critic | `agents/critic.md` | Devil's advocate, BS detector | `@critic` |
| Educator | `agents/educator.md` | Learning design, accessibility | `@educator` |
| Reader | `agents/reader.md` | Audience advocate, engagement | `@reader` |
| Linguist | `agents/linguist.md` | Multilingual, cultural adaptation | `@linguist` |
| Verifier | `agents/verifier.md` | Fact-checker, source quality | `@verifier` |

### Loading Agents

To invoke a specific agent perspective:
```
Load the @strategist persona from agents/strategist.md and review this draft.
```

For Party Mode (multi-agent challenge):
```
/challenge
```

---

## Workflow Overview

```
STRATEGIZE → RESEARCH → DRAFT → CHALLENGE → POLISH → LOCALIZE → VERIFY → PUBLISH
    │            │         │         │          │         │         │         │
  Brief      Sources    Content   Party     Narrative  i18n     Facts     Final
  Angle      Facts      Structure  Mode      Flow       L10n     Sources   Export
```

### Quick Reference

| Workflow | Use Case | Phases | Time |
|----------|----------|--------|------|
| `/article-full` | Comprehensive article | All 8 phases | Deep |
| `/article-quick` | Blog post | Strategy → Draft → Polish | Fast |
| `/article-technical` | Whitepaper/deep-dive | Research-heavy | Thorough |
| `/challenge` | Review existing draft | Party Mode only | Focused |

---

## Skills (Slash Commands)

| Command | Description |
|---------|-------------|
| `/strategize` | Define audience, angle, objectives for article |
| `/research` | Gather sources, facts, examples |
| `/draft` | Create initial article structure and content |
| `/challenge` | Party Mode - multi-agent review and debate |
| `/polish` | Improve narrative flow, fix bullet-point syndrome |
| `/localize` | Adapt for target language/culture |
| `/verify` | Fact-check all claims, validate sources |
| `/publish` | Final QA and export |

---

## Quality Gates

Articles cannot proceed past certain phases without meeting criteria:

### Gate 1: Strategy Complete
- [ ] Target audience clearly defined
- [ ] Unique angle identified (not "another article about X")
- [ ] Success criteria established
- [ ] Scope appropriate for format

### Gate 2: Draft Complete
- [ ] All main points covered
- [ ] Logical structure and flow
- [ ] Examples for abstract concepts
- [ ] No placeholder content

### Gate 3: Challenge Passed
- [ ] Survived Critic review (no BS detected)
- [ ] Expert validated accuracy
- [ ] Educator confirmed accessibility
- [ ] Reader confirmed engagement

### Gate 4: Publication Ready
- [ ] All claims verified or labeled as opinion
- [ ] Sources cited appropriately
- [ ] Tone consistent throughout
- [ ] Localization complete (if applicable)

---

## Tone Guidelines

### Voice Characteristics
- **Professional** but not corporate
- **Confident** but not arrogant
- **Opinionated** but fair (acknowledge other views)
- **Educational** but not condescending
- **Engaging** but not clickbait
- **Positive** but realistic

### Forbidden Patterns
- "In this article, we will..." (just do it)
- "As we all know..." (don't assume)
- "Revolutionary/game-changing/disruptive" (prove it)
- "Simply/just/easily" (dismissive of complexity)
- Excessive hedging ("might", "perhaps", "possibly")
- Marketing superlatives without evidence

### Encouraged Patterns
- Direct statements with evidence
- "Here's what I learned..." (personal experience)
- "The data shows..." (cite it)
- "Critics argue..." (acknowledge opposition)
- Concrete examples over abstract claims
- Questions that engage the reader

---

## File Organization

```
article-forge/
├── .claude/
│   └── CLAUDE.md           # This file
├── agents/                 # Agent persona definitions
│   ├── strategist.md
│   ├── expert.md
│   ├── critic.md
│   ├── educator.md
│   ├── reader.md
│   ├── linguist.md
│   └── verifier.md
├── workflows/              # Multi-phase workflow definitions
│   ├── full-article.md
│   ├── quick-post.md
│   ├── technical-deep.md
│   └── challenge-only.md
├── templates/              # Output templates
│   ├── article-brief.md
│   ├── research-doc.md
│   ├── draft-structure.md
│   └── review-report.md
├── skills/                 # Claude Code slash commands
│   ├── strategize.md
│   ├── research.md
│   ├── draft.md
│   ├── challenge.md
│   ├── polish.md
│   ├── localize.md
│   ├── verify.md
│   └── publish.md
├── articles/               # Your article projects
│   └── [article-slug]/
│       ├── brief.md
│       ├── research.md
│       ├── draft.md
│       ├── reviews/
│       └── final/
└── examples/               # Example workflows
    └── sample-article/
```

---

## Working with Articles

### Starting a New Article

```bash
/strategize "Your article topic or idea"
```

This creates a new article folder and guides you through:
1. Defining target audience
2. Identifying unique angle
3. Setting objectives
4. Scoping content

### Party Mode Challenge

The heart of quality control. Invoke with:

```bash
/challenge articles/my-article/draft.md
```

All agents review simultaneously and debate:
- Critic finds BS and weak arguments
- Expert checks technical accuracy
- Educator ensures accessibility
- Reader tests engagement
- Verifier flags uncited claims

Disagreement between agents is **valuable** - it surfaces blind spots.

### Multilingual Output

```bash
/localize articles/my-article/draft.md --lang fr
```

The Linguist agent adapts content for French audience:
- Not just translation, but cultural adaptation
- Idioms and examples that resonate locally
- Tone adjustments for French professional context

---

## Source Quality Standards

When citing sources, the Verifier rates quality:

| Rating | Source Type | Treatment |
|--------|-------------|-----------|
| 10/10 | Primary research, original data | Cite directly |
| 9/10 | Peer-reviewed academic | Cite directly |
| 8/10 | Official documentation | Cite directly |
| 7/10 | Industry reports (Gartner, etc.) | Cite with context |
| 6/10 | Reputable journalism | Cite with attribution |
| 5/10 | Technical blogs (known experts) | Cite as perspective |
| 4/10 | General blogs | Verify independently |
| 3/10 | Forums, Q&A sites | Use for direction only |
| 2/10 | Social media | Avoid or heavy caveat |
| 1/10 | "Common knowledge" | Must verify |

**Rule:** Claims backed only by sources rated 4 or below must be independently verified or explicitly labeled as "anecdotal" or "opinion."

---

## Anti-Patterns to Avoid

### Content Anti-Patterns
- **Listicle padding** - 10 points when 5 would do
- **Intro bloat** - 3 paragraphs before getting to the point
- **False balance** - Equal weight to unequal positions
- **Expertise theater** - Jargon to sound smart
- **Recency bias** - "New = better" without evidence

### Process Anti-Patterns
- **Skipping challenge** - "It's good enough"
- **Cherry-picking feedback** - Ignoring uncomfortable critiques
- **Scope creep** - Article becomes a book
- **Perfectionism paralysis** - Never publishing

---

## Quick Start

1. **Have an idea?**
   ```
   /strategize "Why most AI projects fail in enterprise"
   ```

2. **Have a draft?**
   ```
   /challenge path/to/your/draft.md
   ```

3. **Need to improve flow?**
   ```
   /polish path/to/your/draft.md
   ```

4. **Ready for French version?**
   ```
   /localize path/to/your/final.md --lang fr
   ```

---

## Philosophy

> "The goal is not to produce content. The goal is to produce content worth reading. If an article doesn't survive the challenge of seven critical perspectives, it's not ready for an audience of thousands."

**Remember:**
- Quality over quantity
- Substance over style
- Reader value over author vanity
- Honest uncertainty over false confidence

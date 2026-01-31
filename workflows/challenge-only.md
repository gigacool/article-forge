# Challenge-Only Workflow

## Overview

A focused workflow for reviewing existing drafts. Use when you already have content and want the multi-agent Party Mode review without going through the full creation process.

**Duration**: 30-60 minutes
**Phases**: 1 (intensive)
**Quality Level**: Depends on input

---

## When to Use

- You wrote a draft outside this system
- Content from another author needs review
- Quick quality check before publication
- Learning what the agents would say about existing content
- Iterating on previously challenged content

---

## Trigger

```
/challenge path/to/draft.md
```

Or for quick mode (Critic + Reader only):

```
/challenge-quick path/to/draft.md
```

---

## Full Challenge (Party Mode)

### Process

1. **Load all five review agents**
   - Critic (BS detection)
   - Expert (technical accuracy)
   - Educator (accessibility)
   - Reader (engagement)
   - Verifier (fact-checking)

2. **Independent review phase**
   Each agent reviews the draft from their perspective

3. **Debate phase**
   Agents discuss disagreements and priorities

4. **Synthesis**
   Consolidated feedback with clear action items

### Agent Focus Areas

| Agent | Primary Questions |
|-------|-------------------|
| **Critic** | Is there BS? Marketing language? Unsupported claims? |
| **Expert** | Is it accurate? Complete? Current? |
| **Educator** | Is it accessible? Well-explained? Progressive? |
| **Reader** | Is it engaging? Worth finishing? Delivers value? |
| **Verifier** | Are claims verified? Sources credible? |

---

## Output Format

### Challenge Report Structure

```markdown
# Challenge Report: [Article Title]

**Date**: [timestamp]
**Reviewers**: Critic, Expert, Educator, Reader, Verifier

## Executive Summary
[2-3 sentence overall assessment]

## Critical Issues (Must Fix)
These block publication:
1. [Issue + specific location + suggested fix]
2. ...

## Strong Recommendations (Should Fix)
These significantly improve quality:
1. [Issue + rationale + suggestion]
2. ...

## Suggestions (Consider)
These would enhance but aren't required:
1. [Idea + potential benefit]
2. ...

## What's Working Well
Don't lose these strengths:
1. [Strength + why it works]
2. ...

## Agent Disagreements
Where reviewers had different opinions:
1. [Topic]:
   - Agent A says: [perspective]
   - Agent B says: [different perspective]
   - Resolution: [recommendation or "author's choice"]

## Detailed Agent Notes

### Critic
[Full critique]

### Expert
[Technical review]

### Educator
[Accessibility assessment]

### Reader
[Engagement evaluation]

### Verifier
[Fact-check results]
```

---

## Quick Challenge Mode

For faster review with reduced scope.

### Agents: Critic + Reader Only

**Critic Quick Pass**:
- Obvious BS or marketing language?
- Unsupported bold claims?
- Bias or hidden agenda?

**Reader Quick Pass**:
- Would I finish reading this?
- Where does attention drop?
- Does it deliver on the headline?

### Quick Report Structure

```markdown
# Quick Challenge: [Title]

## Red Flags
1. [Critical issue if any]

## Engagement Issues
1. [Where readers would drop off]

## Quick Wins
1. [Easy improvements with high impact]

## Verdict
[ ] Ready to publish
[ ] Needs minor fixes
[ ] Needs significant work
[ ] Needs full challenge review
```

---

## How to Use Feedback

### Triage Framework

| Priority | Action | Timeline |
|----------|--------|----------|
| Critical | Must fix before publish | Immediate |
| Strong | Should fix | Before publish |
| Suggestion | Consider | Author discretion |
| Disagreement | Evaluate both sides | Author decides |

### Responding to Feedback

1. **Don't argue with agents** - They represent perspectives, not absolute truth
2. **Document disagreements** - If you reject feedback, note why
3. **Address critical issues** - No exceptions
4. **Be honest about shortcuts** - Quick fixes are OK if acknowledged
5. **Re-challenge if major changes** - Significant rewrites deserve fresh review

---

## Common Scenarios

### Scenario: Draft is mostly good

```
Critical: 0
Strong: 3-5
Suggestions: Several
```

→ Address strong recommendations, cherry-pick suggestions, publish

### Scenario: Significant issues found

```
Critical: 2+
Strong: Many
```

→ Fix critical issues, re-challenge, don't rush to publish

### Scenario: Agents strongly disagree

```
Expert says it's oversimplified
Educator says it's appropriately accessible
```

→ Consider your audience. Both can be right for different readers. Make a conscious choice.

### Scenario: Great content, minor polish needed

```
Critical: 0
Strong: 0-2
Suggestions: Polish items
```

→ Quick fixes, maybe /polish pass, then publish

---

## Re-Challenge Protocol

After significant revisions, consider running challenge again:

```
/challenge path/to/draft-v2.md --compare path/to/draft-v1.md
```

This shows:
- Which issues were addressed
- Any new issues introduced
- Overall quality trajectory

---

## Integration with Other Workflows

Challenge-only can feed into:

- **Full Article Workflow** (Phase 4 replacement)
- **Quick Post Workflow** (Phase 3 replacement)
- **Technical Deep-Dive** (Phase 7 replacement)

Or stand alone for external content review.

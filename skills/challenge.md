# /challenge - Party Mode Review

Multi-agent review session where all perspectives critique and debate the draft.

---

<skill>
name: challenge
description: Run Party Mode multi-agent review - all perspectives challenge the draft
arguments: path_to_draft (optional - uses current article if not specified)
</skill>

---

## Instructions

When invoked with `/challenge` or `/challenge path/to/draft.md`:

### 1. Load All Review Agents

Load personas from:
- `agents/critic.md` - BS detection, bias, marketing language
- `agents/expert.md` - Technical accuracy, completeness
- `agents/educator.md` - Accessibility, learning design
- `agents/reader.md` - Engagement, attention, value delivery
- `agents/verifier.md` - Fact-checking, source quality

### 2. Read the Draft

Load the full draft content. If brief and research exist, also load those for context.

### 3. Independent Review Phase

Each agent reviews from their perspective:

**Critic Reviews For:**
- Marketing language / BS / hype
- Unsupported claims
- Hidden bias or agenda
- Uniqueness (is this just another article?)

**Expert Reviews For:**
- Technical accuracy
- Missing nuance
- Outdated information
- Practical applicability

**Educator Reviews For:**
- Jargon and accessibility
- Missing examples
- Learning progression
- Assumed knowledge

**Reader Reviews For:**
- Engagement and hooks
- Attention drop points
- Promise fulfillment
- Skim-readability

**Verifier Reviews For:**
- Unverified claims
- Source quality
- Missing citations
- Outdated data

### 4. Present Individual Reviews

Share each agent's findings in character:

**Critic:**
> "Paragraph 3: 'revolutionary approach' - this is marketing language. Prove it's revolutionary or call it 'a different approach'. Also, your claim about '70% failure rate' has no citation. Evidence or remove."

**Expert:**
> "Your explanation of the feedback loop is technically correct but misses the key nuance: this only works with psychological safety established. Without that context, readers will fail when they try this."

**Reader:**
> "I stopped reading at paragraph 5. You've buried the practical advice under theory. I came for 'how not to fail' and I'm getting a history lesson. Move the actionable content earlier."

### 5. Debate Phase

Facilitate discussion where agents might disagree:

**Example debate:**
> **Expert**: "We need more technical depth on the 1:1 framework."
>
> **Reader**: "The section is already too long. I'm losing patience."
>
> **Educator**: "Compromise: keep the depth but add a quick-reference box for skimmers, full explanation for those who want it."

Surface these tensions explicitly - author needs to see the tradeoffs.

### 6. Synthesize Findings

Compile into `templates/review-report.md`:

**Critical Issues** (must fix):
- Blocking problems that prevent publication

**Strong Recommendations** (should fix):
- Significant quality improvements

**Suggestions** (consider):
- Nice-to-have enhancements

**What's Working** (don't change):
- Strengths to preserve

**Disagreements** (author decides):
- Conflicts between agent perspectives

### 7. Generate Report

Save to: `articles/[slug]/reviews/challenge-v[X].md`

### 8. Recommend Next Steps

Based on findings:
- Minor issues → `/polish` then publish
- Moderate issues → Author revision then `/challenge` again
- Major issues → Return to `/draft` or `/strategize`

---

## Quick Challenge Mode

For faster review, invoke `/challenge-quick`:

Only loads Critic + Reader agents:
- BS and marketing detection
- Engagement and attention check
- Quick pass, not comprehensive

Use for:
- Blog posts / quick content
- Revisions after full challenge
- Time-constrained reviews

---

## Example Party Mode Session

**User**: `/challenge articles/eng-manager-failure/draft-v1.md`

**[Loading agents...]**

---

**Critic** 🔍
"Three issues found:

1. **Line 23**: 'transformative leadership journey' - This is corporate-speak. Say what you mean or cut it.

2. **Line 45**: You claim 'most new managers fail within 18 months' - Source? I've seen various numbers (6 months, 1 year, 2 years) in different articles. Either cite a specific study or hedge with 'many' instead of 'most'.

3. **Overall**: Your article is sympathetic to managers. That's fine, but you haven't acknowledged that sometimes 'failure' is the right outcome - bad managers SHOULD be moved out. You're framing all failure as tragedy. Is that the nuanced take?"

---

**Expert** 🎯
"Technical concerns:

1. **The 1:1 framework** (Section 3): You describe it accurately but miss a critical prerequisite - psychological safety. Teams without it will experience your framework as interrogation, not support.

2. **Skip-level meetings** advice: You recommend monthly. Recent research (Lara Hogan, 2023) suggests quarterly is better for most orgs to avoid undermining direct managers. Worth updating or acknowledging the debate.

3. **Missing entirely**: Nothing about managing former peers. For new managers promoted internally, this is THE hardest part. Intentional omission or oversight?"

---

**Educator** 📚
"Accessibility notes:

1. **Jargon alert**: 'Radical candor', 'psychological safety', 'servant leadership' - you use these without definition. Your audience (new managers) may not know these terms.

2. **Missing example**: Section 2 talks about 'giving difficult feedback' abstractly. I need a specific example - what does good feedback actually sound like?

3. **Structure suggestion**: The 5 failure patterns are a wall of text. A table or checklist would help readers find themselves in these patterns."

---

**Reader** 👁️
"Engagement assessment:

1. **Hook is good**: The opening scenario pulled me in. Nice work.

2. **Attention drop at Section 4**: Too much theory, not enough 'what do I do Monday morning'. I nearly skimmed past this.

3. **Ending is weak**: You just... stop. I wanted a 'you've got this' moment or a clear next action. The current ending feels like you ran out of things to say.

4. **Promise check**: Title says 'Why managers fail'. Article delivers on that. But subtitle implies you'll help them succeed - that part feels underdeveloped."

---

**Verifier** ✓
"Fact-check results:

| Claim | Status | Notes |
|-------|--------|-------|
| '70% fail in first 18 months' | ⚠️ UNVERIFIED | Common claim, can't find original source |
| Lara Hogan skip-level advice | ✅ VERIFIED | 'Resilient Management', 2019 |
| 'Feedback within 24 hours' rule | ⚠️ DISPUTED | Some sources say ASAP, others say wait for emotions to settle |

Two claims need citations added. One needs the debate acknowledged."

---

**Synthesis** 📋

**Critical (must fix)**:
1. Source the '70% fail' claim or remove
2. Add psychological safety prerequisite to 1:1 section

**Strong Recommendations**:
1. Define jargon terms
2. Add concrete feedback example
3. Strengthen the ending

**Author Decision Needed**:
- Critic vs. author: Is all manager failure tragic, or is some appropriate?
- Expert vs. scope: Add managing-former-peers section or explicitly exclude?

---

## Output

Creates: `articles/[slug]/reviews/challenge-report.md`

Next action recommendations included in report.

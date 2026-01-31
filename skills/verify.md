# /verify - Final Fact-Check

Final verification pass before publication.

---

<skill>
name: verify
description: Final fact-check - verify all claims, validate sources, confirm accuracy
arguments: path_to_draft (optional - uses current article if not specified)
</skill>

---

## Instructions

When invoked with `/verify` or `/verify path/to/draft.md`:

### 1. Load Agent

Load persona from `agents/verifier.md` - rigorous fact-checker.

### 2. Read Final Draft

Load the polished (and optionally localized) draft for final verification.

### 3. Claim Extraction

Identify every factual claim in the article:

- Statistics and numbers
- Historical facts
- Technical specifications
- Quotes and attributions
- Comparative claims ("X is better than Y")
- Causal claims ("X causes Y")
- Temporal claims ("recently", "in 2024")

### 4. Verification Pass

For each claim:

| Claim | Type | Source | Rating | Status |
|-------|------|--------|--------|--------|
| [claim] | [stat/fact/quote] | [source] | [1-10] | [✅/⚠️/❌] |

**Status key:**
- ✅ Verified with quality source (7+)
- ⚠️ Partially verified or lower quality source
- ❌ Cannot verify / contradicted by sources

### 5. Source Quality Audit

Review all cited sources:

**High quality (8-10)**:
- Official documentation
- Peer-reviewed research
- Primary data

**Medium quality (5-7)**:
- Reputable journalism
- Industry reports
- Expert practitioners

**Low quality (1-4)**:
- Unverified blogs
- Social media
- "Common knowledge"

### 6. Currency Check

For time-sensitive information:

| Information | Date | Current? | Action |
|-------------|------|----------|--------|
| [stat/fact] | [when] | [yes/no] | [update/hedge/OK] |

### 7. Consistency Check

Verify internal consistency:
- Numbers don't contradict each other
- Terminology is consistent
- Claims in intro match claims in body

### 8. Citation Verification

For any external sources cited:
- [ ] Links work
- [ ] Source actually says what's claimed
- [ ] Quote is accurate (not paraphrased as direct)
- [ ] Attribution is correct

### 9. Generate Verification Report

**Summary:**
- Total claims: [X]
- Verified (✅): [X]
- Needs attention (⚠️): [X]
- Failed (❌): [X]

**Action Items:**
1. [Required fix 1]
2. [Required fix 2]

**Approved for publication:** [Yes/No/Conditional]

### 10. Recommend Next Step

- All verified: Proceed to publish
- Minor issues: Quick fixes then publish
- Major issues: Return to revision

---

## Verification Modes

### Standard Mode (Default)
Verify all significant claims. Acceptable to skip obvious common knowledge.

### Strict Mode
Every factual claim needs verification. Use for:
- Controversial topics
- Legal/medical/financial content
- Content representing organizations

### Light Mode
Spot-check major claims only. Use for:
- Opinion pieces (clearly labeled)
- Personal narratives
- Time-sensitive content

Invoke with: `/verify --strict` or `/verify --light`

---

## Example Session

**User**: `/verify articles/eng-manager-failure/draft-v3.md`

**Verifier**:
"Running final verification on 'Why Engineering Managers Fail in Their First Year.'

**Claim Inventory:**
I found 23 factual claims. Let me verify each.

---

**VERIFIED (✅):**

| Claim | Source | Rating |
|-------|--------|--------|
| 'Psychological safety' coined by Amy Edmondson | Edmondson, 1999 paper | 10/10 |
| Lara Hogan's skip-level recommendation | Resilient Management, 2019 | 9/10 |
| Google's Project Oxygen findings | re:Work, Google, 2018 | 9/10 |

---

**NEEDS ATTENTION (⚠️):**

| Claim | Issue | Recommendation |
|-------|-------|----------------|
| '70% of managers fail' | Original source not found | Either find original McKinsey source or hedge: 'studies suggest many managers struggle...' |
| 'Feedback within 24 hours' | Disputed - other sources recommend waiting | Acknowledge debate or remove specific timeframe |

---

**FAILED (❌):**

| Claim | Issue | Action Required |
|-------|-------|-----------------|
| 'Netflix has no 1:1s' | Incorrect - they do, just less formally | Remove or correct |

---

**Currency Check:**

| Item | Concern |
|------|---------|
| Gallup engagement stats | From 2022 - still recent enough ✓ |
| Remote work percentages | May have shifted post-2023 - consider hedging |

---

**Recommendation:**
- Fix the Netflix claim (factually wrong)
- Address the '70%' claim (hedge or source)
- Acknowledge feedback timing debate

**Once fixed:** Approved for publication.

Would you like me to suggest specific replacement text?"

---

## Output

Creates: `articles/[slug]/reviews/verification-report.md`

Contents:
- Full claim inventory with status
- Source quality summary
- Required fixes
- Publication approval status

Next step: Fix issues, then `/publish`

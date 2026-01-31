# Full Article Workflow

## Overview

The complete 8-phase workflow for high-quality article production. Use this for important pieces that need to survive rigorous multi-perspective review.

**Duration**: Multiple sessions
**Phases**: 8
**Quality Level**: Maximum

---

## Phase 1: STRATEGIZE

**Agent**: Strategist
**Trigger**: `/strategize "topic or idea"`
**Output**: `articles/[slug]/brief.md`

### Objectives
- Define target audience with precision
- Identify unique angle
- Set success criteria
- Scope the content

### Activities

1. **Audience Definition**
   - Who specifically will read this?
   - What do they already know?
   - What problem are they trying to solve?
   - What's their context when reading?

2. **Angle Discovery**
   - What's YOUR unique perspective?
   - Why this article, why now?
   - What exists already on this topic?
   - What gap does this fill?

3. **Objective Setting**
   - What should readers know/feel/do after reading?
   - How will you measure success?
   - What's the one key takeaway?

4. **Scope Definition**
   - What's explicitly IN scope?
   - What's explicitly OUT of scope?
   - What format (length, style, depth)?

### Quality Gate

- [ ] Audience is specific (can name real people)
- [ ] Angle is unique (not "another article about X")
- [ ] Objectives are measurable
- [ ] Scope matches format

---

## Phase 2: RESEARCH

**Agent**: Expert + Verifier
**Trigger**: `/research`
**Input**: `articles/[slug]/brief.md`
**Output**: `articles/[slug]/research.md`

### Objectives
- Gather authoritative sources
- Collect examples and evidence
- Identify knowledge gaps
- Build factual foundation

### Activities

1. **Source Gathering**
   - Primary sources (documentation, research)
   - Secondary sources (analysis, commentary)
   - Counter-arguments and alternative views
   - Real-world examples and case studies

2. **Fact Verification**
   - Verify key claims
   - Check statistics for recency and accuracy
   - Identify areas of uncertainty
   - Rate source quality

3. **Gap Analysis**
   - What questions remain unanswered?
   - Where is the evidence thin?
   - What assumptions need acknowledging?

### Quality Gate

- [ ] Key claims have rated sources
- [ ] Multiple perspectives represented
- [ ] Gaps explicitly identified
- [ ] Examples are concrete and verified

---

## Phase 3: DRAFT

**Agent**: Author (you) + Educator
**Trigger**: `/draft`
**Input**: `articles/[slug]/brief.md`, `articles/[slug]/research.md`
**Output**: `articles/[slug]/draft-v1.md`

### Objectives
- Create initial content structure
- Write complete first draft
- Ensure logical flow
- Include all key points

### Activities

1. **Structure Design**
   - Outline main sections
   - Plan information hierarchy
   - Design entry points (hook, introduction)
   - Plan conclusion/takeaways

2. **Content Creation**
   - Write complete draft (no placeholders)
   - Include examples and evidence
   - Add transitions between sections
   - Write compelling opening and closing

3. **Self-Review**
   - Read aloud for flow
   - Check against brief objectives
   - Note areas of uncertainty

### Quality Gate

- [ ] All sections complete (no TODOs/placeholders)
- [ ] Structure follows logical progression
- [ ] Opening hooks the reader
- [ ] Conclusion delivers on promise

---

## Phase 4: CHALLENGE (Party Mode)

**Agents**: ALL (Critic, Expert, Educator, Reader, Verifier)
**Trigger**: `/challenge articles/[slug]/draft-v1.md`
**Input**: Complete draft
**Output**: `articles/[slug]/reviews/challenge-report.md`

### Objectives
- Multi-perspective stress test
- Identify weaknesses and blind spots
- Force intellectual honesty
- Surface disagreements between perspectives

### The Party Mode Process

1. **Load all reviewer agents**
2. **Each agent reviews independently, then debates**
3. **Capture agreements and disagreements**
4. **Synthesize actionable feedback**

### Agent Challenges

**Critic**:
- BS detection
- Marketing language removal
- Bias identification
- Uniqueness check

**Expert**:
- Technical accuracy
- Nuance and completeness
- Practical applicability
- Currency of information

**Educator**:
- Accessibility audit
- Jargon check
- Example sufficiency
- Learning progression

**Reader**:
- Engagement mapping
- Attention drop points
- Promise fulfillment
- Skim-readability

**Verifier**:
- Claim verification
- Source quality assessment
- Citation completeness
- Uncertainty acknowledgment

### Quality Gate

- [ ] Critic found no unaddressed BS
- [ ] Expert validated accuracy
- [ ] Educator confirmed accessibility
- [ ] Reader approved engagement
- [ ] Verifier verified key claims

---

## Phase 5: REVISE

**Agent**: Author (you)
**Trigger**: Manual revision
**Input**: `articles/[slug]/draft-v1.md`, `articles/[slug]/reviews/challenge-report.md`
**Output**: `articles/[slug]/draft-v2.md`

### Objectives
- Address all critical feedback
- Resolve agent disagreements
- Strengthen weak sections
- Make deliberate choices about suggestions

### Activities

1. **Triage Feedback**
   - Critical issues (must fix)
   - Strong suggestions (should fix)
   - Optional improvements (consider)
   - Rejected feedback (document why)

2. **Revision**
   - Address each critical issue
   - Implement chosen suggestions
   - Maintain consistent voice
   - Preserve what's working

3. **Decision Log**
   - Document choices made
   - Explain rejected feedback
   - Note remaining concerns

### Quality Gate

- [ ] All critical issues addressed
- [ ] Decisions documented
- [ ] Voice remains consistent
- [ ] No new issues introduced

---

## Phase 6: POLISH

**Agent**: Reader + Educator
**Trigger**: `/polish articles/[slug]/draft-v2.md`
**Input**: Revised draft
**Output**: `articles/[slug]/draft-v3.md`

### Objectives
- Improve narrative flow
- Fix bullet-point syndrome
- Enhance readability
- Perfect pacing

### Activities

1. **Flow Enhancement**
   - Smooth transitions
   - Consistent rhythm
   - Natural progression

2. **Engagement Optimization**
   - Strong hooks at section starts
   - Strategic white space
   - Scannable structure

3. **Final Tone Check**
   - Consistent register
   - Professional but human
   - Confident but not arrogant

### Quality Gate

- [ ] No bullet-point syndrome
- [ ] Smooth transitions throughout
- [ ] Engaging at all points
- [ ] Tone is consistent

---

## Phase 7: LOCALIZE (Optional)

**Agent**: Linguist
**Trigger**: `/localize articles/[slug]/draft-v3.md --lang [target]`
**Input**: Polished draft
**Output**: `articles/[slug]/localized/[lang].md`

### Objectives
- Cultural adaptation (not just translation)
- Natural-feeling target language
- Appropriate tone for culture
- Localized examples and references

### Activities

1. **Cultural Analysis**
   - Identify culture-specific content
   - Plan adaptations
   - Choose terminology approach

2. **Adaptation**
   - Translate/adapt content
   - Replace cultural references
   - Adjust register and tone

3. **Native Review**
   - Read for naturalness
   - Check for translation artifacts
   - Verify cultural appropriateness

### Quality Gate

- [ ] Reads as native content
- [ ] Cultural references resonate
- [ ] Tone matches cultural expectations
- [ ] Technical terms handled appropriately

---

## Phase 8: VERIFY & PUBLISH

**Agent**: Verifier + Strategist
**Trigger**: `/verify articles/[slug]/draft-v3.md` then `/publish`
**Input**: Final draft
**Output**: `articles/[slug]/final/` (publication-ready files)

### Objectives
- Final fact-check
- Confirm objective fulfillment
- Prepare publication assets
- Archive process artifacts

### Activities

1. **Final Verification**
   - Re-check all claims
   - Verify all citations
   - Confirm recency of data

2. **Objective Check**
   - Does it deliver on the brief?
   - Will the target audience be satisfied?
   - Is the unique angle clear?

3. **Publication Prep**
   - Export to required formats
   - Generate metadata (excerpt, tags)
   - Create social snippets
   - Archive source materials

### Quality Gate

- [ ] All claims verified or hedged
- [ ] Citations complete
- [ ] Objectives met
- [ ] Ready for publication

---

## Workflow Summary

```
┌────────────────────────────────────────────────────────────┐
│                    FULL ARTICLE WORKFLOW                    │
├────────────────────────────────────────────────────────────┤
│                                                            │
│  1. STRATEGIZE ─────────────────────────────────────────►  │
│     └─ Define audience, angle, objectives                  │
│                                                            │
│  2. RESEARCH ───────────────────────────────────────────►  │
│     └─ Gather sources, verify facts                        │
│                                                            │
│  3. DRAFT ──────────────────────────────────────────────►  │
│     └─ Create initial content                              │
│                                                            │
│  4. CHALLENGE ──────────────────────────────────────────►  │
│     └─ Party Mode multi-agent review                       │
│           │                                                │
│           ▼                                                │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Critic │ Expert │ Educator │ Reader │ Verifier     │   │
│  │    ▼         ▼         ▼          ▼         ▼       │   │
│  │         DEBATE AND SYNTHESIZE                       │   │
│  └─────────────────────────────────────────────────────┘   │
│           │                                                │
│           ▼                                                │
│  5. REVISE ─────────────────────────────────────────────►  │
│     └─ Address feedback                                    │
│                                                            │
│  6. POLISH ─────────────────────────────────────────────►  │
│     └─ Improve flow, fix style                             │
│                                                            │
│  7. LOCALIZE (optional) ────────────────────────────────►  │
│     └─ Adapt for target culture                            │
│                                                            │
│  8. VERIFY & PUBLISH ───────────────────────────────────►  │
│     └─ Final checks, export                                │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

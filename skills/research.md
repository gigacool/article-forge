# /research - Research Phase

Gather sources, verify facts, and build the factual foundation for your article.

---

<skill>
name: research
description: Conduct research for article - gather sources, verify facts, compile evidence
arguments: article_slug (optional - uses current if not specified)
</skill>

---

## Instructions

When invoked with `/research` or `/research [slug]`:

### 1. Load Agents

Load personas from:
- `agents/expert.md` - For evaluating source quality and technical accuracy
- `agents/verifier.md` - For fact-checking and source rating

### 2. Locate Article Brief

1. If slug provided: `articles/[slug]/brief.md`
2. If no slug: Ask which article or look for most recent
3. Verify brief exists and is approved

### 3. Extract Research Needs

From the brief, identify:
- Key claims that need sourcing
- Statistics or data needed
- Examples or case studies to find
- Counter-arguments to research
- Technical details to verify

### 4. Conduct Research Session

Guide author through structured research:

**Phase A: Source Gathering**
- "What sources do you already have?"
- Use web search if needed to find authoritative sources
- Rate each source using the Verifier's scale (1-10)
- Prioritize primary sources (docs, research) over secondary (blogs, articles)

**Phase B: Fact Verification**
- Verify key claims from the brief
- Check statistics for recency and accuracy
- Cross-reference important facts
- Flag areas where evidence is thin

**Phase C: Perspective Collection**
- Find supporting perspectives
- Actively seek counter-arguments (don't strawman)
- Note areas of genuine debate/uncertainty

**Phase D: Example Hunting**
- Find concrete examples for abstract points
- Verify example accuracy
- Assess example relevance to target audience

### 5. Compile Research Document

Fill in `templates/research-doc.md` with:
- Source inventory with quality ratings
- Verified facts and data
- Multiple perspectives (not just supporting views)
- Knowledge gaps (what couldn't be verified)
- Examples and case studies

Save to: `articles/[slug]/research.md`

### 6. Research Quality Assessment

As the Verifier, assess:
- Source quality distribution (how many high vs low quality?)
- Confidence level for each article section
- Claims that need extra scrutiny during challenge phase

### 7. Recommend Next Step

- If research is solid: Proceed to `/draft`
- If gaps remain: Continue research or adjust brief scope
- If fundamental issues: Return to `/strategize`

---

## Example Interaction

**User**: `/research`

**Expert/Verifier**:
"Looking at your brief on 'Why engineering managers fail' - I need to build a solid factual foundation.

Let me identify what we need to source:

1. **The '70% fail' claim** - I see this cited everywhere but need the original source. Do you have it?

2. **Common failure patterns** - Your brief lists 5 patterns. For each one, I need either:
   - Research/data supporting it
   - Named examples (with permission or public knowledge)
   - Your direct experience (labeled as such)

3. **Counter-perspective** - Not everyone agrees new managers fail more than other transitions. Should we address this?

What existing sources do you have, and where should I search for additional evidence?"

---

## Source Quality Quick Reference

| Rating | Type | Trust Level |
|--------|------|-------------|
| 10 | Primary research, original data | Cite directly |
| 8-9 | Peer-reviewed, official docs | Cite directly |
| 6-7 | Industry reports, reputable journalism | Cite with context |
| 4-5 | Expert blogs, technical posts | Verify independently |
| 1-3 | Forums, social media, "common knowledge" | Avoid or verify |

---

## Output

Creates: `articles/[slug]/research.md` using the research-doc template

Quality gate check before proceeding:
- [ ] Key claims have sources rated 6+
- [ ] Statistics are recent (within 2-3 years for fast-moving fields)
- [ ] Counter-arguments researched, not strawmanned
- [ ] Knowledge gaps explicitly documented

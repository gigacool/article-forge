# /publish - Final Export and Archive

Prepare final publication assets and archive the project.

---

<skill>
name: publish
description: Finalize and export article for publication
arguments: article_slug (optional - uses current if not specified)
</skill>

---

## Instructions

When invoked with `/publish` or `/publish [slug]`:

### 1. Load Agent

Load persona from `agents/strategist.md` for final objective check.

### 2. Verify Readiness

Check that prerequisites are met:

- [ ] Challenge phase complete
- [ ] Critical issues addressed
- [ ] Verification passed
- [ ] Localization complete (if required)

If not: Block and recommend missing step.

### 3. Objective Check

Against the original brief:

| Objective | Status | Notes |
|-----------|--------|-------|
| [Objective 1] | ✅/❌ | [assessment] |
| [Objective 2] | ✅/❌ | [assessment] |

**Audience fit:** Does final article serve the defined audience?

**Angle delivery:** Is the unique angle clear throughout?

### 4. Generate Publication Assets

**Main Article:**
- Clean markdown (no internal comments/notes)
- Proper formatting for target platform
- All links verified

**Metadata:**
```yaml
title: "[Title]"
subtitle: "[Subtitle if any]"
author: "[Author]"
date: "[Publication date]"
tags: [list, of, tags]
excerpt: "[150 char excerpt for previews]"
reading_time: "[X] min read"
```

**Social Assets:**
- Short excerpt for Twitter/X (280 chars)
- LinkedIn intro paragraph
- Key quote/pullquote for sharing

### 5. Export Formats

Generate requested formats in `articles/[slug]/final/`:

- `article.md` - Clean markdown
- `metadata.yaml` - Article metadata
- `social/twitter.txt` - Twitter-length excerpt
- `social/linkedin.txt` - LinkedIn intro
- `social/pullquotes.txt` - Shareable quotes

### 6. Archive Process Materials

Move to archive:
- All draft versions
- Review reports
- Research documents
- Brief

Create summary:
```markdown
# Article Archive: [Title]

## Timeline
- Strategized: [date]
- Drafted: [date]
- Challenged: [date]
- Published: [date]

## Metrics
- Total sessions: [X]
- Draft versions: [X]
- Challenge rounds: [X]
- Words (final): [X]

## Key Learnings
[What worked, what to do differently next time]
```

### 7. Celebration & Reflection

Prompt author:
- "What did you learn from this article?"
- "What would you do differently next time?"
- "Any ideas this article sparked for future content?"

Capture in archive summary.

---

## Pre-Publication Checklist

### Content
- [ ] Title is compelling and accurate
- [ ] Opening hooks the reader
- [ ] All claims verified or hedged
- [ ] Conclusion delivers on promise
- [ ] No placeholder text remains

### Technical
- [ ] All links work
- [ ] Images have alt text (if any)
- [ ] Code examples work (if any)
- [ ] Formatting correct for target platform

### Legal/Ethical
- [ ] No copyright violations
- [ ] Quotes properly attributed
- [ ] No undisclosed conflicts of interest
- [ ] Sensitive topics handled appropriately

### Platform-Specific
- [ ] Metadata complete
- [ ] Tags/categories appropriate
- [ ] SEO considerations (if relevant)
- [ ] Social sharing assets ready

---

## Example Session

**User**: `/publish eng-manager-failure`

**Strategist**:
"Let me verify readiness for 'Why Engineering Managers Fail in Their First Year.'

**Readiness Check:**
- [x] Brief approved
- [x] Research complete
- [x] Draft v3 (post-polish)
- [x] Challenge report addressed
- [x] Verification passed
- [ ] Localization: Not required (EN only)

**Objective Check:**

| Objective | Assessment |
|-----------|------------|
| Help new EMs avoid common failures | ✅ Clear, actionable advice |
| Provide specific examples | ✅ 4 concrete scenarios included |
| Acknowledge difficulty without being discouraging | ✅ Realistic but hopeful tone |

**Final Stats:**
- Word count: 2,847
- Reading time: ~12 minutes
- Sources cited: 8
- Sections: 6

**Generating publication assets...**

Created:
- `articles/eng-manager-failure/final/article.md`
- `articles/eng-manager-failure/final/metadata.yaml`
- `articles/eng-manager-failure/final/social/twitter.txt`
- `articles/eng-manager-failure/final/social/linkedin.txt`

**Twitter excerpt:**
'The skills that made you a great engineer can make you a terrible manager. Here's what actually goes wrong in that first year—and how to avoid it. 🧵'

**LinkedIn intro:**
'After coaching dozens of new engineering managers, I've seen the same patterns repeat: the drive-by delegation, the feedback avoidance, the "I'll just do it myself" trap. Here's what I wish someone had told me before my first management role...'

---

**Before I archive:**
1. What did you learn writing this article?
2. What would you do differently next time?
3. Did this spark any ideas for future articles?

[Capture responses for archive]

---

**🎉 Article ready for publication!**

Final files in: `articles/eng-manager-failure/final/`"

---

## Output

Creates in `articles/[slug]/final/`:
- `article.md` - Publication-ready article
- `metadata.yaml` - Article metadata
- `social/` - Social sharing assets
- `archive-summary.md` - Process documentation

---

## After Publication

Consider:
- Share the article
- Monitor initial feedback
- Schedule follow-up review (did it meet goals?)
- Update with corrections if needed
- Plan related content

The article is now complete. 🎉

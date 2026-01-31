# /polish - Improve Narrative Flow

Fix bullet-point syndrome, improve transitions, and enhance readability.

---

<skill>
name: polish
description: Polish article - improve flow, fix style issues, enhance readability
arguments: path_to_draft (optional - uses current article if not specified)
</skill>

---

## Instructions

When invoked with `/polish` or `/polish path/to/draft.md`:

### 1. Load Agents

Load personas from:
- `agents/reader.md` - Engagement and flow perspective
- `agents/educator.md` - Clarity and accessibility perspective

### 2. Read the Draft

Load the current draft. This should be post-challenge, with critical issues already addressed.

### 3. Flow Analysis

Identify common style issues:

**Bullet-Point Syndrome**
- Lists that should be prose
- Choppy, disconnected points
- Missing narrative thread

**Transition Problems**
- Abrupt section changes
- Missing logical connectors
- Reader whiplash

**Pacing Issues**
- Sections too dense/too thin
- Inconsistent rhythm
- Energy drops

**Tone Inconsistencies**
- Formal/informal shifts
- Confident/hedging swings
- Voice changes

### 4. Polish Passes

Make these improvements:

**Pass 1: Transitions**
- Add bridging sentences between sections
- Connect ideas with logical flow
- Ensure each section builds on the previous

**Pass 2: Narrative**
- Convert list-heavy sections to prose where appropriate
- Add narrative thread through the article
- Create momentum toward conclusion

**Pass 3: Rhythm**
- Vary sentence length
- Break up long paragraphs
- Add white space strategically

**Pass 4: Voice**
- Consistent tone throughout
- Remove hedging where confidence is warranted
- Eliminate remaining corporate-speak

### 5. Read Aloud Test

As the Reader, simulate reading aloud:
- Flag sentences that are awkward to read
- Mark transitions that feel forced
- Note where natural pauses should go

### 6. Final Checks

**Engagement verification:**
- [ ] Opening still hooks
- [ ] No attention dead zones
- [ ] Ending lands with impact

**Accessibility verification:**
- [ ] Flow helps comprehension
- [ ] Complex ideas still have examples
- [ ] Jargon still defined/avoided

### 7. Save Polished Version

Save to: `articles/[slug]/draft-v[X+1].md`

Note what changed in commit/version notes.

---

## Common Polish Patterns

### Bullet-Point Syndrome Fix

**Before:**
```markdown
Benefits of 1:1s:
- Build trust
- Surface problems early
- Provide coaching opportunities
- Align on goals
```

**After:**
```markdown
Regular 1:1s build the foundation of your management practice. They're where trust develops through consistent attention, where you catch problems before they become crises, and where coaching happens naturally in context. Most importantly, they're where you and your report align on what success looks like—so you're not surprised during performance reviews.
```

### Transition Enhancement

**Before:**
```markdown
## Setting Expectations

Clear expectations prevent confusion.

## Giving Feedback

Feedback should be specific and timely.
```

**After:**
```markdown
## Setting Expectations

Clear expectations prevent confusion. But expectations alone aren't enough—you also need to tell people how they're doing against those expectations.

## Giving Feedback

That's where feedback comes in. Effective feedback is specific and timely...
```

### Pacing Improvement

**Before (too dense):**
[400-word paragraph with 6 ideas]

**After:**
[150-word paragraph, idea 1-2]

[100-word paragraph, idea 3-4]

[150-word paragraph, idea 5-6, transition]

---

## Example Session

**User**: `/polish articles/eng-manager-failure/draft-v2.md`

**Reader/Educator**:
"Reading through the revised draft. Good news: critical issues are fixed. Now let's make it flow.

**Issue 1: Section 3 transition**
You end Section 2 with feedback, then Section 3 jumps to delegation with no bridge. I suggest adding:

> 'Feedback helps people grow in their current work. But as a manager, you also need to grow what work they can handle. That's where delegation comes in—and where many new managers struggle.'

**Issue 2: Bullet-point syndrome in Section 4**
Your 'common mistakes' list is 8 bullets. This reads like a checklist, not an article. Let me rewrite as narrative:

> 'The most common delegation mistake is the drive-by handoff: you describe the task in a meeting, assume it's understood, and disappear. Three weeks later you discover the work went in the wrong direction—not because your report is incompetent, but because you never confirmed alignment...'

**Issue 3: The ending**
Current ending: 'Management is hard. Be patient with yourself.'

This is weak. Try:

> 'You will fail at some of this. Every manager does. The question isn't whether you'll make mistakes—it's whether you'll learn from them fast enough to keep your team's trust. Start with one practice from this article. Master it. Then add another. That's how management competence is built: not in dramatic transformations, but in small, consistent improvements.'

Want me to apply these changes?"

---

## Output

Creates: `articles/[slug]/draft-v[X+1].md` (polished version)

Next steps:
- If localization needed: `/localize`
- If ready: `/verify` then publish

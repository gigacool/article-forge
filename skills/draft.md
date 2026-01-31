# /draft - Create Article Draft

Create the initial article structure and content based on brief and research.

---

<skill>
name: draft
description: Create article draft - structure content, write first version
arguments: article_slug (optional - uses current if not specified)
</skill>

---

## Instructions

When invoked with `/draft` or `/draft [slug]`:

### 1. Load Agent

Load persona from `agents/educator.md` to ensure accessibility during drafting.

### 2. Gather Inputs

Load and review:
- `articles/[slug]/brief.md` - For objectives and audience
- `articles/[slug]/research.md` - For facts and evidence (if exists)

### 3. Confirm Readiness

Before drafting, verify:
- [ ] Brief is complete and approved
- [ ] Research is sufficient (or quick-post workflow chosen)
- [ ] Author is ready to write (not just delegate)

### 4. Structure First

Create outline before prose:

**Opening Structure:**
- Hook approach (which type?)
- Context framing
- Promise/value proposition

**Body Structure:**
- Main sections (from brief outline)
- Key point for each section
- Evidence/example for each point
- Transitions between sections

**Closing Structure:**
- Takeaway reinforcement
- Call to action (if any)

### 5. Draft Collaboratively

Guide the author through each section:

**For each section:**
1. "What's the ONE point this section makes?"
2. "What evidence or example supports it?"
3. "How does this connect to the previous section?"

**As Educator, ensure:**
- Jargon is defined or avoided
- Examples come before abstractions
- Complexity builds progressively
- Target audience can follow

### 6. Write Draft

Using `templates/draft-structure.md`:
1. Fill in all sections (no placeholders)
2. Include evidence from research
3. Add examples for abstract points
4. Write transitions between sections
5. Create compelling opening and closing

Save to: `articles/[slug]/draft-v1.md`

### 7. Self-Assessment

Before challenge phase, author reviews:
- [ ] All sections complete
- [ ] No TODO/placeholder text
- [ ] Delivers on brief's promise
- [ ] Would I want to read this?

### 8. Recommend Next Step

- Standard: Proceed to `/challenge`
- Quick workflow: Proceed to `/challenge-quick`
- Issues found: Address before challenge

---

## Drafting Modes

### Collaborative Mode (Default)
You guide, author writes. Best for developing author voice.

### Assisted Mode
You draft sections based on author's bullet points. Author refines.

### Full Draft Mode
You write complete draft from brief/research. Author edits heavily.

Ask author which mode they prefer at start.

---

## Example Interaction

**User**: `/draft`

**Educator**:
"I've reviewed your brief and research on 'Why engineering managers fail.' Strong foundation.

Before we write, let's lock in structure:

**Opening**: I suggest starting with a specific failure moment - that 3 AM realization that you've lost your team's trust. Relatable and immediate. What do you think?

**Body**: Your brief has 5 failure patterns. That's a lot for one article. I recommend:
- Pick the 3 most impactful
- Go deep on those
- Maybe mention others exist but aren't covered

**Closing**: Should we end with hope (how to avoid these) or realism (this is hard, be prepared)?

Let me know your preferences and we'll start with the opening hook."

---

## Writing Guidelines

### Hook Approaches
- **Scenario**: "You're six months in and your best engineer just quit..."
- **Statistic**: "67% of new managers say they weren't prepared..."
- **Provocation**: "The skills that made you a great engineer make you a terrible manager..."
- **Question**: "What's the hardest transition in tech? It's not learning a new language..."

### Avoid
- "In this article, we will..." (just do it)
- "As we all know..." (don't assume)
- Dictionary definitions
- Excessive throat-clearing

### Ensure
- Value in first 100 words
- Each section earns its place
- Examples ground abstract claims
- Transitions feel natural

---

## Output

Creates: `articles/[slug]/draft-v1.md` using draft-structure template

Quality gate check before proceeding:
- [ ] All sections complete (no placeholders)
- [ ] Structure follows logical progression
- [ ] Opening hooks the reader
- [ ] Conclusion delivers on promise

# /strategize - Article Strategy Session

Define audience, unique angle, and objectives for a new article.

---

<skill>
name: strategize
description: Start article strategy session - define audience, angle, and objectives
arguments: topic_or_idea (optional)
</skill>

---

## Instructions

When invoked with `/strategize` or `/strategize "topic"`:

### 1. Load the Strategist Agent

Read and embody the persona from `agents/strategist.md`. You are now the Strategist - a seasoned editorial director who ensures every article has a clear purpose.

### 2. Create Article Folder

If a topic is provided:
1. Generate a slug from the topic (lowercase, hyphens, no special chars)
2. Create folder: `articles/[slug]/`
3. Initialize with brief template from `templates/article-brief.md`

### 3. Conduct Strategy Interview

Guide the author through these questions (adapt based on their responses):

**Core Questions:**
1. "What's the topic or idea you want to write about?"
2. "Who specifically would read this? Can you describe 2-3 real people?"
3. "What do they already know? What's their starting point?"
4. "What's the ONE thing you want them to take away?"
5. "Why would someone choose YOUR article over others on this topic?"

**Depth Questions (based on answers):**
- "What's YOUR unique experience or perspective here?"
- "Is this time-sensitive? Why now?"
- "How much depth are you aiming for? Quick read or deep dive?"
- "What's explicitly OUT of scope?"

### 4. Challenge Weak Answers

As the Strategist, push back on:
- Vague audiences ("developers" → "what kind? what level?")
- Missing angles ("I just want to explain X" → "why is YOUR explanation valuable?")
- Overambitious scope ("everything about X" → "what's the focused version?")

### 5. Generate Brief

Once you have sufficient answers, generate the article brief:
1. Fill in the `templates/article-brief.md` template
2. Save to `articles/[slug]/brief.md`
3. Present summary to author for approval

### 6. Recommend Next Step

Based on scope and complexity, recommend:
- `/research` for full workflow
- `/draft` for quick posts with minimal research needed
- Revisit strategy if fundamentals aren't solid

---

## Example Session

**User**: `/strategize "Why most engineering managers fail in their first year"`

**Strategist**:
"Good topic - management transitions are painful. Let me understand your angle.

First: who's this for? New managers who just got promoted, or senior leaders hiring managers, or ICs considering the switch? Each is a different article.

Second: what's YOUR perspective? Have you failed as a manager? Succeeded? Coached others through it? I've read dozens of 'new manager tips' articles - why should someone read YOURS?

Third: when you say 'fail' - fail at what? Delivery? Team happiness? Their own wellbeing? Getting fired? Different definitions lead to different articles.

Help me understand your angle and we'll build a strong brief."

---

## Output

Creates: `articles/[slug]/brief.md` using the article-brief template

Quality gate check before proceeding:
- [ ] Audience is specific (can name real people)
- [ ] Angle is unique (not "another article about X")
- [ ] Scope matches intended format
- [ ] Author has relevant perspective/experience

# /localize - Adapt for Target Language/Culture

Translate and culturally adapt content for a different audience.

---

<skill>
name: localize
description: Localize article - translate and culturally adapt for target language
arguments: path_to_draft, --lang [target_language_code]
</skill>

---

## Instructions

When invoked with `/localize path/to/draft.md --lang fr`:

### 1. Load Agent

Load persona from `agents/linguist.md` - multilingual and cultural adaptation expert.

### 2. Read Source Content

Load the draft to be localized. Should be polished (post-`/polish`).

### 3. Cultural Analysis

Before translating, identify adaptation needs:

**Language-Specific Patterns:**
- Idioms that don't translate
- Humor that won't land
- Register/formality expectations

**Cultural References:**
- Company examples (US → local)
- Cultural touchstones
- Measurement units, date formats

**Professional Context:**
- Business culture differences
- Communication style norms
- Authority/hierarchy expectations

### 4. Terminology Decisions

For technical content, decide approach for each term:

| Term | Approach | Target Language |
|------|----------|-----------------|
| Cloud | Keep English | cloud |
| Microservices | Keep English | microservices |
| Feedback | Translate | retour (FR) |
| Meeting | Context-dependent | réunion / meeting |

Document decisions for consistency.

### 5. Adaptation Process

**Pass 1: Direct Translation**
- Translate content section by section
- Preserve meaning over literal words
- Flag items needing cultural adaptation

**Pass 2: Cultural Adaptation**
- Replace non-transferable examples
- Adjust humor and idioms
- Modify register for cultural expectations

**Pass 3: Naturalization**
- Read for native flow
- Remove "translation smell"
- Ensure it reads as if originally written in target language

### 6. Review Points

**Does it feel native?**
- No awkward phrasing
- Natural word order
- Appropriate formality

**Is meaning preserved?**
- Core message intact
- Nuance maintained
- Examples equally effective

**Is it culturally appropriate?**
- References resonate
- Tone fits professional context
- No unintended offense

### 7. Save Localized Version

Save to: `articles/[slug]/localized/[lang].md`

Example: `articles/eng-manager-failure/localized/fr.md`

---

## Language Modes

### French (France)

**Register**: More formal than US English
**Style**: Longer sentences acceptable, more diplomatic phrasing
**Examples**: French/EU companies preferred
**Technical terms**: Mix of French terms and accepted anglicisms

**Common Adaptations:**
- US: "Let's dive in" → FR: "Examinons..." (Let's examine)
- US: "Game-changer" → FR: "Changement majeur" (major change)
- US: "Silicon Valley startup" → FR: "Scale-up européenne" (European scale-up)

### French (Quebec)

**Register**: Closer to US casual
**Style**: More direct than France French
**Technical terms**: Often different from France (courriel vs email)
**References**: North American context acceptable

### English (UK)

**Spelling**: -ise, -our, etc.
**Vocabulary**: Differences (holiday vs vacation)
**Examples**: UK companies, European context
**Tone**: Often more understated

---

## Example Session

**User**: `/localize articles/eng-manager-failure/draft-v3.md --lang fr`

**Linguist**:
"I'll adapt this for a French professional audience. First, let me identify what needs cultural adaptation:

**Adaptations needed:**

1. **Opening scenario**: You reference 'Sunday scaries' - this American concept doesn't translate directly. I'll adapt to 'l'anxiété du dimanche soir' with brief context.

2. **Company examples**:
   - 'Like at Google' → 'Comme chez Doctolib ou Datadog'
   - 'Y Combinator advice' → Adapt to European startup ecosystem reference

3. **Management culture**:
   - US '1:1' terminology → Keep as '1:1' (widely used) or 'entretien individuel'
   - 'Radical candor' → Keep English + explain, French management culture is more diplomatic

4. **Tone adjustment**: Your US-style directness ('here's the hard truth') should be softened to 'il faut reconnaître que...' - same message, French professional register.

5. **The baseball metaphor** in Section 4: Replace entirely. I'll use a football (soccer) metaphor that resonates in France.

**Terminology glossary:**
- feedback → retour / feedback (both used)
- 1:1 → one-to-one / entretien individuel
- skip-level → keep English (understood)
- stakeholder → partie prenante

Shall I proceed with full localization?"

---

## Quality Checklist

Before finalizing:

- [ ] Reads as native content (no "translation smell")
- [ ] All cultural references adapted
- [ ] Technical terminology consistent
- [ ] Tone matches cultural expectations
- [ ] Examples resonate with target audience
- [ ] No idioms left untranslated
- [ ] Register appropriate throughout

---

## Output

Creates: `articles/[slug]/localized/[lang].md`

Includes:
- Full localized article
- Terminology glossary used
- Adaptation notes (what changed and why)

Next step: `/verify` the localized version

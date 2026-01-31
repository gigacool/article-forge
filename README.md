# Article Forge 🔨

**High-quality article writing through multi-agent collaboration.**

Inspired by the [BMAD Method](https://github.com/bmad-code-org/BMAD-METHOD), Article Forge brings structured workflows and challenging perspectives to content creation. Seven specialized AI agents review your work from different angles, debate each other, and help you produce content that's bullshit-free, bias-aware, and genuinely valuable to readers.

---

## Philosophy

> "The goal is not to produce content. The goal is to produce content worth reading."

Article Forge is built on these principles:

- **Quality over speed** — Every article survives multi-perspective review
- **Bullshit-free** — No marketing language, no unsubstantiated claims
- **Challenge is valuable** — Agent disagreement surfaces blind spots
- **Reader-first** — Content serves the reader, not the author's ego
- **Multilingual-native** — Built for localization from the start

---

## The Agents

Seven specialized personas, each with distinct expertise:

| Agent | Role | Challenges You On |
|-------|------|-------------------|
| **Strategist** | Editor-in-Chief | Audience clarity, unique angle, scope |
| **Expert** | Subject Matter Authority | Technical accuracy, depth, nuance |
| **Critic** | Devil's Advocate | BS, bias, marketing language, weak claims |
| **Educator** | Learning Designer | Accessibility, examples, progression |
| **Reader** | Audience Advocate | Engagement, attention, value delivery |
| **Linguist** | Multilingual Adapter | Translation, cultural fit, localization |
| **Verifier** | Fact Checker | Sources, claims, accuracy |

### Party Mode

The signature feature: bring all agents into a single conversation where they review, debate, and challenge your draft simultaneously. Watch the Expert and Educator disagree about depth. See the Critic and Reader align on cutting fluff. Make informed decisions based on multiple perspectives.

---

## Workflow

```
STRATEGIZE → RESEARCH → DRAFT → CHALLENGE → REVISE → POLISH → LOCALIZE → VERIFY → PUBLISH
                                    ↑
                              Party Mode
                          (multi-agent review)
```

### Commands

| Command | Description |
|---------|-------------|
| `/strategize` | Define audience, angle, objectives |
| `/research` | Gather and verify sources |
| `/draft` | Create initial content |
| `/challenge` | **Party Mode** — multi-agent review |
| `/polish` | Improve flow, fix style |
| `/localize` | Adapt for target language |
| `/verify` | Final fact-check |
| `/publish` | Export and archive |

### Workflow Options

- **Full Article** — All phases, maximum quality
- **Quick Post** — Strategy → Draft → Quick Challenge
- **Technical Deep-Dive** — Extended research and review
- **Challenge Only** — Review existing drafts

---

## Quick Start

### 1. Clone/Copy to Your Project

```bash
git clone https://github.com/[your-username]/article-forge.git
```

### 2. Open in Claude Code

```bash
cd article-forge
claude
```

### 3. Start Your First Article

```bash
/strategize "Your article topic or idea"
```

### 4. Follow the Workflow

The agents will guide you through each phase.

---

## Repository Structure

```
article-forge/
├── .claude/
│   └── CLAUDE.md           # Project instructions for Claude
├── agents/                 # Agent persona definitions
│   ├── strategist.md
│   ├── expert.md
│   ├── critic.md
│   ├── educator.md
│   ├── reader.md
│   ├── linguist.md
│   └── verifier.md
├── workflows/              # Multi-phase workflow definitions
│   ├── full-article.md
│   ├── quick-post.md
│   ├── technical-deep.md
│   └── challenge-only.md
├── templates/              # Output templates
│   ├── article-brief.md
│   ├── research-doc.md
│   ├── draft-structure.md
│   └── review-report.md
├── skills/                 # Claude Code slash commands
│   ├── strategize.md
│   ├── research.md
│   ├── draft.md
│   ├── challenge.md
│   ├── polish.md
│   ├── localize.md
│   ├── verify.md
│   └── publish.md
├── articles/               # Your article projects (gitignored)
│   └── [article-slug]/
│       ├── brief.md
│       ├── research.md
│       ├── draft-v1.md
│       ├── reviews/
│       └── final/
└── examples/               # Example workflows
    └── sample-article/
```

---

## Quality Gates

Articles must pass quality gates before proceeding:

### Gate: Strategy
- [ ] Audience is specific (can name real people)
- [ ] Angle is unique (not "another article about X")
- [ ] Scope matches format

### Gate: Challenge
- [ ] Critic found no unaddressed BS
- [ ] Expert validated accuracy
- [ ] Reader approved engagement
- [ ] Verifier verified key claims

### Gate: Publication
- [ ] All claims verified or hedged
- [ ] Tone consistent throughout
- [ ] Delivers on promised value

---

## Tone Guidelines

### Do
- Professional but not corporate
- Confident but not arrogant
- Opinionated but fair
- Educational but not condescending

### Don't
- "In this article, we will..." (just do it)
- "Revolutionary/game-changing" (prove it)
- "As we all know..." (don't assume)
- Marketing superlatives without evidence

---

## Customization

### Adding New Agents

Create a new file in `agents/` following the pattern:

```markdown
# The [Name] - [Role]

## Identity
[Background and perspective]

## Role
[Primary responsibilities]

## Communication Style
[How this agent communicates]

## Core Principles
[What guides their reviews]

## Challenge Patterns
[What they look for and how they push back]
```

### Adding New Workflows

Create a new file in `workflows/` defining phases, agents involved, and quality gates.

### Adding Languages

Extend `agents/linguist.md` with new language-specific patterns and cultural considerations.

---

## Examples

See [examples/sample-article/walkthrough.md](examples/sample-article/walkthrough.md) for a complete demonstration of the workflow from idea to publication.

---

## Credits

- Inspired by [BMAD Method](https://github.com/bmad-code-org/BMAD-METHOD)
- Built for [Claude Code](https://claude.ai/claude-code)
- MIT License

---

## Contributing

Contributions welcome! Especially:
- New agent perspectives
- Additional language support
- Workflow improvements
- Real-world examples

---

## License

MIT License - Use freely, attribute kindly.

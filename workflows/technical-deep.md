# Technical Deep-Dive Workflow

## Overview

An extended workflow for comprehensive technical content: whitepapers, architecture guides, technical tutorials, and deep explainers. Emphasizes accuracy, completeness, and expert-level validation.

**Duration**: Multiple sessions over days/weeks
**Phases**: 10 (expanded from full workflow)
**Quality Level**: Maximum + Technical Rigor

---

## When to Use

- Technical whitepapers
- Architecture decision records (ADRs)
- Comprehensive tutorials (not quickstarts)
- Technology comparisons/evaluations
- Best practices guides
- Post-mortems and case studies

## Key Differences from Full Workflow

| Aspect | Full Article | Technical Deep-Dive |
|--------|--------------|---------------------|
| Research depth | Moderate | Extensive |
| Code examples | Optional | Required |
| Peer review | Party Mode | Party Mode + External |
| Verification | Key claims | All claims |
| Testing | N/A | Code must work |

---

## Phase 1: STRATEGIZE

Same as Full Article Workflow, plus:

### Additional Questions

- **Technical scope**: What technologies/versions?
- **Prerequisites**: What must readers already know?
- **Depth calibration**: Conceptual? Implementation? Both?
- **Code requirements**: Language, framework, versions?
- **Reproducibility**: Should readers be able to follow along?

### Technical Brief Additions

```markdown
## Technical Scope
- Technologies: [list with versions]
- Prerequisites: [required knowledge]
- Environment: [OS, tools, dependencies]

## Code Standards
- Language(s): [specific versions]
- Style: [documented, tested, production-quality]
- Repository: [link if applicable]
```

---

## Phase 2: TECHNICAL RESEARCH

**Agents**: Expert + Verifier (intensive mode)

### Extended Research Activities

1. **Documentation Review**
   - Official docs for all technologies
   - Release notes for recent changes
   - Known issues and limitations

2. **Source Code Analysis** (when applicable)
   - How does it actually work?
   - What's not in the docs?
   - Edge cases and gotchas

3. **Hands-On Validation**
   - Build prototypes
   - Test claims practically
   - Measure what you claim to measure

4. **Expert Consultation**
   - Who else has done this?
   - What do practitioners say?
   - What are the debates in the community?

### Research Documentation

```markdown
## Sources

### Primary (Documentation)
- [list with dates accessed]

### Secondary (Analysis)
- [list with credibility notes]

### Practical Validation
- [what I tested myself]

### Expert Input
- [who I consulted, what they said]
```

---

## Phase 3: ARCHITECTURE/OUTLINE

**Agent**: Expert + Educator

### Detailed Outlining

Before writing prose, create detailed technical outline:

```markdown
# [Title]

## 1. Introduction
   - Hook: [specific scenario or problem]
   - Context: [why this matters now]
   - Scope: [what we'll cover and won't]
   - Prerequisites: [what reader needs to know]

## 2. Conceptual Foundation
   - 2.1 [Core concept 1]
     - Definition
     - Why it matters
     - Simple example
   - 2.2 [Core concept 2]
     ...

## 3. Implementation Deep-Dive
   - 3.1 [Component/step 1]
     - Explanation
     - Code example
     - Common mistakes
   - 3.2 [Component/step 2]
     ...

## 4. Trade-offs and Alternatives
   - When to use this approach
   - When NOT to use it
   - Alternative approaches
   - Decision framework

## 5. Production Considerations
   - Scaling
   - Monitoring
   - Common issues
   - Troubleshooting

## 6. Conclusion
   - Summary
   - Next steps
   - Resources
```

---

## Phase 4: CODE DEVELOPMENT

**Agent**: Expert
**Separate from prose writing**

### Code Quality Standards

All code examples must be:

- [ ] **Working** - Actually runs without errors
- [ ] **Complete** - No missing imports or setup
- [ ] **Commented** - Explains non-obvious parts
- [ ] **Tested** - Unit tests where appropriate
- [ ] **Versioned** - Specific versions documented
- [ ] **Reproducible** - Reader can run it

### Code Review Checklist

- [ ] Follows language idioms
- [ ] No security vulnerabilities
- [ ] Error handling present
- [ ] Not overly clever (readable > clever)
- [ ] Production-quality (not just tutorial-quality)

---

## Phase 5: DRAFT

Same as Full Article Workflow, plus:

### Technical Writing Standards

- **Show, then explain** - Code first, explanation after
- **Progressive complexity** - Simple → advanced
- **Explicit assumptions** - State what you're assuming
- **Version everything** - Date and version all tools
- **Working examples** - Every code block should work

---

## Phase 6: TECHNICAL REVIEW

**Agent**: Expert (intensive mode)
**Additional**: External technical reviewer if possible

### Expert Deep Review

Beyond standard Party Mode:

1. **Accuracy audit**
   - Every technical claim verified
   - Code tested independently
   - Edge cases considered

2. **Completeness check**
   - Missing steps?
   - Assumed knowledge not stated?
   - Error scenarios not covered?

3. **Currency check**
   - Is this approach still recommended?
   - Any deprecations since writing?
   - Version compatibility issues?

### External Review (Optional but Recommended)

If possible, have someone else:
- Follow the tutorial end-to-end
- Try to break the code
- Note where they got confused

---

## Phase 7: CHALLENGE (Party Mode)

Same as Full Article Workflow.

All agents review, but Expert has veto power on technical accuracy.

---

## Phase 8: REVISE

Same as Full Article Workflow, plus:

### Technical Revision Priorities

1. **Fix any code that doesn't work** (blocking)
2. **Correct technical inaccuracies** (blocking)
3. **Add missing context/prerequisites** (high priority)
4. **Improve explanations** (medium priority)
5. **Polish prose** (lower priority)

---

## Phase 9: POLISH + CODE FINALIZATION

### Prose Polish
Same as Full Article Workflow.

### Code Finalization

- [ ] All code blocks syntax-highlighted
- [ ] Line numbers where helpful
- [ ] Copy-paste friendly formatting
- [ ] Repository link if applicable
- [ ] Version/date stamps on code

---

## Phase 10: VERIFY & PUBLISH

### Extended Verification

1. **Technical verification**
   - Fresh environment test (can someone else run this?)
   - All links working
   - All code blocks correct
   - Version information current

2. **Standard verification**
   - Fact-check claims
   - Source citations complete
   - Objectives met

3. **Maintenance plan**
   - How will this be kept current?
   - What might break when dependencies update?
   - Who owns ongoing maintenance?

---

## Quality Gates Summary

### Blocking (Must Fix)

- [ ] Code doesn't compile/run
- [ ] Technical claim is wrong
- [ ] Security vulnerability in example
- [ ] Missing critical prerequisites
- [ ] Outdated information presented as current

### High Priority

- [ ] Incomplete error handling
- [ ] Missing edge case discussion
- [ ] Unclear explanations of complex concepts
- [ ] No troubleshooting guidance

### Nice to Have

- [ ] Perfect prose flow
- [ ] Comprehensive alternatives discussion
- [ ] Beautiful diagrams
- [ ] Example repository

---

## Workflow Summary

```
┌────────────────────────────────────────────────────────────────┐
│                TECHNICAL DEEP-DIVE WORKFLOW                     │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│  1. STRATEGIZE ─────────────────────────────────────────────►  │
│     └─ + Technical scope, prerequisites, code standards        │
│                                                                │
│  2. TECHNICAL RESEARCH ─────────────────────────────────────►  │
│     └─ Docs, source code, hands-on validation                  │
│                                                                │
│  3. ARCHITECTURE/OUTLINE ───────────────────────────────────►  │
│     └─ Detailed technical structure                            │
│                                                                │
│  4. CODE DEVELOPMENT ───────────────────────────────────────►  │
│     └─ Working, tested, documented code                        │
│                                                                │
│  5. DRAFT ──────────────────────────────────────────────────►  │
│     └─ Prose + code integration                                │
│                                                                │
│  6. TECHNICAL REVIEW ───────────────────────────────────────►  │
│     └─ Expert deep review + external if possible               │
│                                                                │
│  7. CHALLENGE (Party Mode) ─────────────────────────────────►  │
│     └─ All agents, Expert has veto                             │
│                                                                │
│  8. REVISE ─────────────────────────────────────────────────►  │
│     └─ Code fixes first, then prose                            │
│                                                                │
│  9. POLISH + CODE FINALIZE ─────────────────────────────────►  │
│     └─ Prose flow + code formatting                            │
│                                                                │
│  10. VERIFY & PUBLISH ──────────────────────────────────────►  │
│      └─ Fresh environment test + maintenance plan              │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

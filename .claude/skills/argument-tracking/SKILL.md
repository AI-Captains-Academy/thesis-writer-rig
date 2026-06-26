---
name: argument-tracking
harnessId: thesis:argument-tracking
description: |
  This skill provides argument consistency tracking systems for thesis
  writing. Covers claim registry, logical flow mapping, evidence tracking,
  and fallacy detection across sections.

  Use when: setting up argument tracking, checking consistency, managing
  logical flow, or detecting fallacies.
---

# Argument Tracking Skill

## Invocation Triggers
Apply this skill when:
- Setting up argument tracking
- Checking logical consistency
- Managing argument flow
- Detecting fallacies

## Tracking Systems Overview

### Core Tracking Databases
| Database | Tracks |
|----------|--------|
| **Claim Registry** | All claims, their evidence, and status |
| **Logical Flow Map** | Chain of reasoning from premise to conclusion |
| **Evidence Registry** | What evidence supports which claims |
| **Contradiction Log** | Where arguments conflict |

## Claim Registry

### Template
```markdown
## Claim Registry: [THESIS TITLE]

### Primary Thesis Claim
- **Statement**: [central thesis statement]
- **First stated**: Introduction, paragraph [X]
- **Restated**: Conclusion, paragraph [Y]
- **Supported by**: [list of supporting claims]

### Supporting Claim 1
- **Statement**: [claim text]
- **Section**: §3, paragraph [X]
- **Evidence**: (Smith, 2023) — [what it says]
- **Counter-argument**: [opposing view]
- **Response**: [how counter is addressed]
- **Status**: [Supported / Needs evidence / Contradicted]
```

## Logical Flow Map

### Chain of Reasoning Template
```markdown
## Argument Flow: [THESIS TITLE]

### Deductive Chain
1. PREMISE: [starting assumption] → Section [X]
2. CLAIM: [intermediate conclusion] → Section [Y]
3. CLAIM: [intermediate conclusion] → Section [Z]
4. CONCLUSION: [thesis proven] → Conclusion

### Status Per Link
| Link | From → To | Evidence | Status |
|------|-----------|---------|--------|
| 1 | Premise → Claim 1 | (Author, Year) | Sound |
| 2 | Claim 1 → Claim 2 | (Author, Year) | Sound |
| 3 | Claim 2 → Conclusion | (Author, Year) | Needs support |
```

## Evidence Registry

### Template
```markdown
## Evidence Registry: [THESIS TITLE]

### [CLAIM]
- **Stated at**: Section [X], paragraph [Y]
- **Evidence**: (Smith, 2023) — [summary]
- **Supports**: [how it supports the claim]
- **Strength**: [Strong / Moderate / Weak]
- **Counter-evidence**: [opposing data if any]

### Source-to-Claim Matrix
| Source | Claim 1 | Claim 2 | Claim 3 | Counter-arg |
|--------|---------|---------|---------|-------------|
| Smith (2023) | Supports | - | - | - |
| Jones (2022) | - | Supports | - | - |
| Brown (2021) | - | - | Supports | Challenges |
```

## Fallacy Detection

### Common Fallacies in Academic Writing

| Fallacy | Description | Example | Detection |
|---------|-------------|---------|-----------|
| Ad hominem | Attacks person, not argument | "Smith is biased" | Check if argument addressed |
| Straw man | Misrepresents opponent | Oversimplified counter | Check if counter is fair |
| False cause | Correlation = causation | "A rose, B fell, so A caused B" | Check for alternative explanations |
| Hasty generalization | Too few examples | One study = universal claim | Check sample size |
| Either/or | False dichotomy | "Either ban or fail" | Check for middle ground |
| Appeal to authority | Authority = truth | "Harvard says so" | Check if evidence provided |
| Circular reasoning | Conclusion as premise | "Bad because harmful" | Check if premise is independent |
| Slippery slope | Unproven chain | "X will lead to Y will lead to Z" | Check each step is proven |

## Consistency Checklist

### Per Section
- [ ] Topic sentence makes a clear claim
- [ ] Claim is supported by cited evidence
- [ ] Evidence is accurately represented
- [ ] Analysis connects evidence to claim
- [ ] No contradictions with previous sections
- [ ] Terms used consistently

### Per Thesis (Full Audit)
- [ ] Primary claim stated in introduction
- [ ] Primary claim restated in conclusion (new words)
- [ ] Each supporting claim has evidence
- [ ] Counter-arguments addressed fairly
- [ ] No contradictions between sections
- [ ] No dropped threads (raised but unresolved)
- [ ] Terms defined on first use, used consistently
- [ ] No fallacies detected
- [ ] Conclusion follows from premises

## Common Argument Errors

### Contradiction
| Error | Example | Fix |
|-------|---------|-----|
| Direct contradiction | §2 says X, §5 says not-X | Revise one |
| Shifting definition | "Engagement" means different things | Standardize definition |
| Unsupported shift | Argument changes direction | Add transition explaining |

### Dropped Threads
| Error | Example | Fix |
|-------|---------|-----|
| Unresolved sub-argument | Raised in §2, never addressed again | Resolve or remove |
| Forgotten counter | Counter raised, never responded to | Add response |
| Dropped evidence | Source cited in §2, never used again | Integrate or remove |

### Evidence Mismatch
| Error | Example | Fix |
|-------|---------|-----|
| Overstatement | Source "suggests," writer says "proves" | Match hedging |
| Cherry-picking | Only supportive sources cited | Add contrary sources |
| Misrepresentation | Source says X, citation implies Y | Re-read and correct |

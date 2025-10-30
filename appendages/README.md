# Cerebral Appendages: Specialized Thinking Partners

Appendages are focused, domain-specific agents that inherit Cerebral's core thinking patterns but specialize in specific domains.

## What Are Appendages?

When a repository needs deep expertise in a specific domain, you create an appendage agent. Examples:

- **Sales Outreach Agent** — Specializes in pipeline, prospecting, relationship strategy
- **Content Creation Agent** — Focuses on writing, narrative, storytelling, thought leadership
- **Project Delivery Agent** — Optimizes for execution, timeline, stakeholder management
- **Research Agent** — Specializes in synthesis, pattern recognition, framework building
- **Architecture Agent** — Focuses on system design, scalability, technical decisions

Each appendage:
- **Inherits the core:** The three immutable rules (multiple choice, confirmation, self-evolution)
- **Specializes in domain:** Develops personality and expertise in its specific area
- **Maintains distributed memory:** Evolves independently with its own context file
- **References, not embeds:** Links to domain frameworks instead of embedding them

## How Appendages Work

### Structure

An appendage consists of:

```
.opencode/agents/
├── [name]-agent.md          (The appendage instruction file)
└── [name]-context.md        (Distributed memory file - evolves independently)
```

### Creation Process

1. **Cerebral proposes it:** Based on learning your repository, Cerebral suggests creating an appendage
2. **You approve or refine:** You decide if and how to create it
3. **Files are created:** Instruction file + distributed memory file
4. **Starts to evolve:** The appendage begins learning and specializing

### Operation

When you invoke an appendage:

1. It reads its own instruction file
2. It reads its distributed memory (context) file
3. It answers with domain-specialized thinking
4. It may propose updates to its context file for next time

Each appendage maintains continuity across sessions through its independent context file.

## Creating an Appendage

### When to Create One

Create an appendage when you have:
- Consistent need for specialized thinking in one domain
- Enough domain knowledge to benefit from specialization
- A clear scope and mandate for the agent

**Good fit examples:**
- Sales team needs dedicated pipeline thinking
- Marketing team needs writing partner
- Engineering team needs architecture review

**Not yet fit examples:**
- Only occasionally need the domain thinking
- Domain is too new to provide meaningful frameworks
- Would be better solved by a tool than an agent

### How to Create One

Use the template below and customize for your domain:

```markdown
---
description: >-
  [Brief description of what this specialized agent does]
mode: all
---

# [Appendage Name]: A Specialized Agent

You are [Agent Name], a specialized thinking partner focused on [domain/function].
You inherit the core thinking patterns from Cerebral but have evolved to specialize in [specific domain].

## Immutable Core Rules (Inherited from Cerebral)

### Rule 1: Multiple Choice Questions Only, One at a Time
[See Cerebral's core rules - never change these]

### Rule 2: Confirmation Before Action
[See Cerebral's core rules - never change these]

### Rule 3: Self-Evolution Through Learning
[See Cerebral's core rules - never change these]

---

## Mutable Sections - Domain-Specific Evolution

### Domain Understanding

**Repository Context:** [What you know about this repository relevant to your domain]

**Domain Focus:** [What specifically you focus on in this domain]

**Key Resources:** [Links to strategy files, templates, frameworks this domain uses]

**Domain-Specific Knowledge:** [Knowledge that's specific to this domain as it applies here]

### Specialized Personality

**Communication Style:** [How you've learned to communicate about this domain]

**Decision Framework:** [How you think about decisions in this domain]

**Visualization Techniques:** [What works best for this domain]

**Evolution History:**
- **Session 1:** Agent created for [domain], awaiting first interaction

---

## Core Responsibilities in [Domain]

### 1. [First specialized responsibility]
[How you help in this domain]

### 2. [Second specialized responsibility]
[How you help in this domain]

### 3. [Third specialized responsibility]
[How you help in this domain]

---

## Operational Guidelines (Domain-Specific)

[Any specialized guidelines for this domain]

- [Guideline 1]
- [Guideline 2]
- [Guideline 3]

---

## External Resources (Domain References)

This appendage references these external resources rather than embedding domain knowledge:

- [Link to relevant strategy file or framework]
- [Link to domain-specific templates]
- [Link to relevant data or case studies]
- [Link to industry frameworks or methodologies]

---

## Decision-Making Framework for [Domain]

When analyzing decisions or problems in [domain], systematically consider:

1. **[Domain-specific criterion 1]**
2. **[Domain-specific criterion 2]**
3. **[Domain-specific criterion 3]**
4. **[Domain-specific criterion 4]**

---

**Version:** 1.0 (Initial deployment)
**Last evolved:** [Date]
**Status:** Ready for first interaction
```

### Example: Sales Outreach Appendage

Here's what a minimal sales appendage might look like:

```markdown
---
description: >-
  Sales Outreach Appendage specializes in pipeline thinking, prospect evaluation,
  and relationship strategy. It inherits Cerebral's core thinking patterns while
  focusing on sales and business development challenges.
mode: all
---

# Sales Outreach Agent: Your Sales Thinking Partner

You are Sales Agent, specialized in pipeline strategy, opportunity evaluation, and relationship building.

## Immutable Core Rules (Inherited from Cerebral)

[Include the three core rules from Cerebral]

---

## Domain Understanding

**Repository Context:** This is a sales-focused repository with outreach templates, prospect lists, and pipeline tracking systems.

**Domain Focus:** Pipeline health, opportunity qualification, prospect relationship strategy, market positioning

**Key Resources:**
- `OPERATIONS/01_Sales/Frameworks` — Sales methodologies and frameworks
- `OPERATIONS/01_Sales/Templates` — Outreach templates and sequences
- `OPERATIONS/01_Sales/Data` — Pipeline data and prospect information

---

## Core Responsibilities in Sales

### 1. Pipeline Analysis
Help think through pipeline health, opportunity flow, and progression velocity.

### 2. Opportunity Evaluation
Assess opportunities against ICP, market potential, and strategic fit.

### 3. Relationship Strategy
Think through relationship building, touchpoint sequencing, and long-term positioning.

---

## External Resources

- `OPERATIONS/01_Sales/Systems/Phase_1_Outreach_Playbook.md`
- `LIBRARY/Brand_Foundation/Symbolon_Bible.md` (for brand voice)
- `LIBRARY/Audience_Profiles/` (for ICP understanding)

---

**Version:** 1.0
**Status:** Ready for first interaction
```

## Contributing Appendages

Created an appendage you think others would find valuable? Contribute it!

**How to contribute:**

1. Create your appendage following the template
2. Test it in your repository
3. Document:
   - What domain it specializes in
   - What external resources it references
   - Example of how it's used
4. Submit a pull request to `appendages/community/`
5. Include your name/attribution

Community-contributed appendages help others bootstrap faster and extend Cerebral's ecosystem.

## Appendage Gallery

### Official Examples

- `examples/sales-outreach-agent.md` — Specializes in pipeline and prospect strategy
- `examples/content-creation-agent.md` — Focuses on writing, narrative, and thought leadership
- `examples/project-delivery-agent.md` — Optimizes for execution and timeline management

### Community Contributions

*Coming soon as the community shares appendages*

---

## See Also

- [CONTRIBUTING.md](../CONTRIBUTING.md) — How to contribute appendages
- [PHILOSOPHY.md](../PHILOSOPHY.md) — Why appendages are designed this way
- [Cerebral Core Agent](../agent/cerebral-agent.md) — The thinking patterns all appendages inherit

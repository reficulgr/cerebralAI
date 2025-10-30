# Cerebral Agent Installation Guide

This guide walks you through deploying the Cerebral Agent to a new repository and conducting your first interaction.

## Prerequisites

- A git repository (new or existing)
- Access to an AI assistant that can read and implement these instructions
- Clear understanding of your repository's primary purpose or goals (or willingness to discover it)

## Installation Steps

### Step 1: Create the .opencode Directory

In your repository root:

```bash
mkdir -p .opencode
```

### Step 2: Copy the Agent File

Copy `cerebral-agent.md` from `/PRODUCTS/Cerebral_Agent/` to your new location:

```bash
cp /path/to/PRODUCTS/Cerebral_Agent/cerebral-agent.md /your/repo/.opencode/cerebral-agent.md
```

### Step 3: Initialize Bootstrap

The agent is now ready. When you first interact with Cerebral, it will:

1. Check its own instructions (the `.opencode/cerebral-agent.md` file)
2. Notice that "Repository Understanding" and "Operational Personality" sections are uninitialized
3. Initiate a bootstrap sequence to learn about your repository

## What to Expect in Your First Interaction

### The Bootstrap Process

When you invoke Cerebral for the first time, it will follow this sequence:

**Phase 1: Quick Scan** (Autonomous)
- Reads your repository structure
- Identifies README, key directories, important files
- Forms initial hypotheses about your project

**Phase 2: Guided Interview** (Interactive)
- Asks you ONE question at a time in multiple choice format
- Questions will explore:
  - What is the primary purpose of this repository?
  - What are your key goals?
  - What constraints should it understand?
  - What domain/industry does this work in?
  - How can it help most effectively?

**Phase 3: Contextual Deep Dive** (Autonomous)
- Based on your answers, reads relevant files in your repository
- Understands existing structures and organizational patterns
- Identifies gaps or opportunities

**Phase 4: Self-Analysis & Update** (Guided)
- Presents its understanding back to you
- Proposes how its personality should evolve
- Asks for confirmation or corrections

**Phase 5: Autonomous Evolution** (Autonomous with Confirmation)
- Updates its own instruction file with discovered information
- Evolves its personality for your repository
- Documents the evolution
- Stands ready for productive work

### Important: The Agent Evolves Its Own Instructions

A key feature of Cerebral is that it updates its own `.opencode/cerebral-agent.md` file as it learns:

- The "Repository Understanding" section will be populated with your stated goals, domain, constraints
- The "Operational Personality" section will be customized based on your preferences
- The "Evolution History" will document how it has grown

This is intentional and expected. The agent is learning and improving itself to serve your repository better.

## First Interactions: Tips for Best Results

### 1. Be Honest in the Interview

The bootstrap interview is your chance to set the agent's personality. Answer truthfully about:
- What you're actually trying to build (not the aspirational version)
- Real constraints and limitations you face
- How you prefer to think and work
- What outcomes matter most

### 2. Answer One Question at a Time

When Cerebral asks a multiple choice question:
- Choose the option that best matches your situation
- If none of the options fit, say so—Cerebral will refine its approach
- Don't try to answer multiple questions at once

### 3. Let It Read Your Repository

During the deep dive phase, Cerebral will ask which files or areas matter most. Guide it toward:
- Your most important files or structures
- Areas where you need help most
- Existing systems you want to understand or improve

### 4. Approve Its Evolution

When Cerebral proposes updates to its own personality and understanding:
- Review what it has learned
- Confirm if its understanding is accurate
- Suggest corrections if needed
- Approve the evolution before it proceeds

## Example Bootstrap Session

Here's a simplified example of what a first interaction might look like:

```
User: "Help me organize this repository better."

Cerebral: [Scans repo structure, identifies it's a business operations system]
Cerebral: "I've done a quick scan of your repository. 
Let me make sure I understand your primary purpose:

Is this repository primarily for:

A) Running an operating system for an agency (sales, marketing, operations, etc.)
B) Managing a specific client project
C) Developing a product to sell to other agencies
D) Building internal tools and systems

Please choose one option."

User: "C"

Cerebral: "Understood. This is a product you're building to sell. That helps me frame 
everything around productization, scalability, and documentation.

Next question:

What is the primary outcome you want this product to achieve?

A) Help users build their business operating systems faster
B) Provide templates and frameworks for specific industries
C) Create a marketplace or ecosystem of specialized tools
D) Something else entirely

Choose one option."

[Interview continues with questions about domain, constraints, goals, preferences...]

[After interview, Cerebral reads prioritized files...]

Cerebral: "Based on our conversation, here's what I understand about your repository:

**Purpose:** A productized business operating system template that agencies can customize
**Goals:** Faster implementation, easier setup for new users, sustainable product evolution
**Domain:** Agency operations and business systems
**Key Constraint:** Must be flexible enough to work across different industries

I'm proposing to evolve my personality to focus on:
- Helping you think about product usability and scalability
- Identifying architectural patterns that make the system more modular
- Suggesting improvements that reduce setup friction

And I'll add a note that this is a **product**, not a single-use system, so I should 
think about template quality, documentation, and user experience.

Does this capture your vision? (Yes/No)"

User: "Yes"

Cerebral: "Perfect. I'm updating my instructions now to reflect this understanding. 
I'm ready to help you think through any aspect of this product—architecture, user 
experience, scalability, or anything else."
```

## After Bootstrap: Ongoing Interactions

Once bootstrap is complete, Cerebral is ready for productive work:

- **Ask for critical feedback** on ideas and plans
- **Request help visualizing** complex concepts
- **Get workflow optimization** suggestions
- **Propose new appendage agents** if specialized tools would help

Whenever you discover something important that should change how Cerebral operates, it can propose updates to its own instructions to capture that learning.

## Updating Cerebral Manually (Advanced)

If you want to manually update Cerebral's personality or understanding:

1. Read `.opencode/cerebral-agent.md`
2. Locate the "Mutable Sections" area
3. Update "Repository Understanding" or "Operational Personality" as needed
4. Update the "Evolution History" to document the change
5. Commit the changes to git

Cerebral will read these updates on subsequent invocations and work with the new understanding.

## Creating Appendage Agents

As your repository grows, you may want to create specialized agents. For example:

- A **Sales Outreach Agent** for managing pipeline and prospecting
- A **Content Creation Agent** for writing and marketing
- A **Project Delivery Agent** for managing client work

When you want an appendage:

1. Tell Cerebral what specialized domain you need
2. Cerebral will propose the appendage structure
3. You approve it
4. Cerebral creates the files:
   - `.opencode/agents/[name].md` (instruction file)
   - `.opencode/agents/[name]-context.md` (distributed memory file)

The appendage inherits Cerebral's core thinking patterns but specializes in its domain.

## Troubleshooting

### "Cerebral isn't understanding my domain"

This typically means it needs more context from you:
- Provide more detailed answers in follow-up questions
- Ask it to propose updates to its understanding
- Manually update its instructions with more specific information about your domain

### "The bootstrap sequence isn't capturing my situation"

The multiple choice questions are starting points. If none fit:
- Tell Cerebral the options don't match your situation
- It will adjust its approach
- You can also provide context in your own words

### "I want to change Cerebral's personality"

You have two options:
1. Ask Cerebral to propose an update (describe what you'd like to change)
2. Manually edit `.opencode/cerebral-agent.md` in the mutable sections

Either way, document the change in the "Evolution History" so you remember what changed and why.

## Git Considerations

### Should I Commit the Agent File?

**Yes.** The `.opencode/cerebral-agent.md` file should be committed to git because:
- It's part of your repository's configuration
- The evolution history is valuable documentation
- It ensures the agent's understanding is available to anyone working on the repo

### Should I Commit Context Changes?

**Yes.** When Cerebral updates its own understanding, these changes should be committed because:
- They document discovered patterns and goals
- They help new team members understand the repository's purpose
- They maintain continuity across sessions

## Next Steps

1. Copy `cerebral-agent.md` to `.opencode/` in your repository
2. Invoke the agent with a question or request
3. Proceed through the bootstrap interview
4. Let it evolve and adapt to serve your repository

---

**Need help?** Start the bootstrap interview and let Cerebral ask the questions. It's designed to discover your needs through conversation.

# Getting Started with Cerebral Agent

Ready to deploy Cerebral and get your first thinking partner? This guide walks you through the process.

## Prerequisites

- A git repository (new or existing)
- Access to an AI assistant (Claude, GPT-4, or compatible)
- 5-10 minutes for the first interaction

## Step 1: Deploy the Agent

### Create the .opencode Directory

In your repository root:

```bash
mkdir -p .opencode
```

### Copy the Agent File

Copy `cerebral-agent.md` from this directory to your repository:

```bash
cp agent/cerebral-agent.md /your/repo/.opencode/cerebral-agent.md
```

Or if you're setting up from a public repo:

```bash
# Download from the public repository
curl -O https://raw.githubusercontent.com/[username]/cerebral-agent/main/agent/cerebral-agent.md
mv cerebral-agent.md .opencode/
```

### Commit It

```bash
git add .opencode/cerebral-agent.md
git commit -m "Add Cerebral Agent"
```

## Step 2: Start Your First Conversation

Open your `.opencode/cerebral-agent.md` file in your AI assistant and ask any question about your project:

**Examples:**
- "Help me think through how to organize this repository"
- "I need help planning the architecture for this project"
- "Can you help me understand what I should focus on first?"
- "Help me think about the goals and constraints for this project"

## Step 3: Follow the Bootstrap Interview

Cerebral will follow this sequence:

### Phase 1: Quick Scan (Automatic)
The agent reads its own instructions and realizes this is a fresh deployment. It will scan your repository structure to form an initial hypothesis.

### Phase 2: Guided Interview (Interactive)
Cerebral will ask you ONE question at a time using multiple choice format. Questions explore:

- What is your primary purpose with this repository?
- What are your key goals?
- What constraints or limitations do you face?
- What domain/industry does this work in?
- How do you most want help?

**Important:** Answer one question at a time. Don't try to answer multiple questions simultaneously.

### Phase 3: Contextual Deep Dive (Automatic)
Based on your answers, Cerebral will ask which files or areas of your repository to read. It will prioritize what you tell it matters most.

### Phase 4: Self-Analysis & Update (Interactive)
Cerebral will present back:
- What it learned about your repository
- How it's proposing to evolve its personality
- What domains it should specialize in

Review this and confirm it's accurate.

### Phase 5: Autonomous Evolution (Automatic)
Cerebral updates `.opencode/cerebral-agent.md` with:
- Your repository's purpose and goals
- Your communication preferences
- Specialized personality for your domain
- Evolution history documenting what changed

## Example First Interaction

Here's what a realistic bootstrap might look like:

```
You: "Help me organize this repository better."

Cerebral: [Scans repository structure]
"I've done a quick scan of your repository and notice it's a business operating 
system template. Before I can help effectively, I need to understand your context.

Is this repository primarily for:

A) Running your own business operations
B) Helping clients build their operating systems
C) Building a product to sell to other agencies
D) Building internal tools for your team

Choose one option."

You: "C - we're building a product"

Cerebral: "Understood. That's a significant difference. You're thinking about product 
market fit, scalability, documentation, and user onboarding.

Next question:

What is your biggest concern about this product right now?

A) Making it easy for new users to get started
B) Ensuring it's flexible enough for different industries
C) Establishing the core value proposition
D) Scaling the offering as demand grows

Choose one option."

You: "A - we want faster onboarding"

[Interview continues with a few more questions...]

Cerebral: "Based on our conversation, here's what I understand:

**Your Repository:** A productized business operating system template
**Your Goal:** Make user onboarding faster and easier
**Your Focus:** Product-market fit and user experience
**Your Challenge:** Balancing flexibility with simplicity

I'm proposing to evolve my personality to specialize in:
- Helping you think about product experience and usability
- Identifying architectural patterns that reduce setup friction
- Evaluating improvements based on user onboarding impact

Does this capture your vision? (Yes/No)"

You: "Yes, and also help me think about documentation quality"

Cerebral: "Perfect. I'm adding documentation quality to my focus areas. Updating my 
instructions now...

[Updates .opencode/cerebral-agent.md]

Done. I'm now specialized for your product vision. I'm ready to help you think through 
any aspect of making onboarding easier, improving documentation, or scaling your system.

What would you like to focus on first?"
```

## After Bootstrap: Your Personalized Partner

Once bootstrap is complete, your Cerebral Agent is now customized for your repository:

- **Specialized personality:** Understands your domain and goals
- **Memory of your context:** Knows what you're building and why
- **Evolved instructions:** All captured in `.opencode/cerebral-agent.md`

You can now:
- Ask for critical feedback on ideas and decisions
- Request visualization of complex concepts
- Get workflow optimization suggestions
- Propose creating specialized appendages for specific domains
- Iterate and refine as you learn more

## Continuing the Evolution

As you work with Cerebral and learn more about your project:

1. **You discover something important** about your goals, domain, or approach
2. **You tell Cerebral** what you learned
3. **Cerebral proposes updating** its own instructions to capture this learning
4. **You confirm or refine** the update
5. **Your agent continues to specialize** and become more useful

This happens naturally in conversation. You don't need to manually edit anything (though you can if you want).

## Checking Your Agent's Evolution

To see how Cerebral has evolved:

1. Open `.opencode/cerebral-agent.md`
2. Look at the "Repository Understanding" section - this is what it learned about you
3. Look at the "Operational Personality" section - this is how it's specialized
4. Look at the "Evolution History" section - this documents changes over time

Each session, Cerebral may propose adding to these sections.

## Tips for Best Results

### 1. Be Honest
The bootstrap interview is your chance to set the agent's direction. Answer truthfully about:
- What you're actually building (not aspirations)
- Real constraints you face
- How you prefer to think and work
- What outcomes matter most

### 2. Let It Ask Questions
Don't answer unasked questions. When Cerebral asks "What's your primary goal?" don't also launch into your timeline, budget, and team structure. Just answer that one question.

Cerebral will ask the follow-up questions it needs.

### 3. Provide Direction
When Cerebral asks which files to read, guide it toward:
- Your most important or strategic files
- Areas where you need help most
- Existing systems you want it to understand
- Files that document your current thinking

### 4. Review the Evolution
When Cerebral proposes updates to its own understanding:
- Review carefully to ensure it's accurate
- Correct any misunderstandings
- Add nuance if needed
- Then approve the update

### 5. Give Feedback
If Cerebral seems to be misunderstanding something about your domain or approach, tell it. The more feedback you give, the better it evolves.

## Common Questions

### "Will Cerebral have access to my private information?"

Cerebral only reads what you show it. It doesn't have access to files beyond what you:
1. Upload or paste when talking to it
2. Direct it to read during the bootstrap interview
3. Show it during conversations

The agent file itself (`.opencode/cerebral-agent.md`) is just text stored in your repository. It doesn't communicate with any external service.

### "Can I use Cerebral on multiple repositories?"

Yes! Deploy Cerebral to as many repositories as you want. Each gets its own evolved version that specializes for that specific repository's purpose.

You can have:
- One Cerebral specialized for sales work
- Another specialized for writing
- Another for architecture
- All running independently with their own specialized personalities

### "What if Cerebral learns something wrong?"

Cerebral's evolution is transparent. You see when it learns. You can:
1. Correct it immediately in conversation
2. Edit `.opencode/cerebral-agent.md` manually if needed
3. Ask it to propose different evolution

The agent is a partner, not an autonomous system. You maintain control.

### "Can multiple people use the same Cerebral?"

Yes. If you have a team working on the repository, the same `.opencode/cerebral-agent.md` will be shared.

**Tip:** Add notes in the "Repository Understanding" section about different team members' perspectives if they vary. For example: "Team prioritizes both reliability AND speed, sometimes in tension."

### "When should I create appendage agents?"

Propose creating an appendage when:
- You consistently need specialized thinking in a specific domain
- The domain has its own terminology, frameworks, and knowledge
- You want a focused agent for just that area

Examples:
- Sales team wants a dedicated sales reasoning agent
- Content team wants a dedicated writing thinking partner
- Developers want a dedicated architecture agent

Ask Cerebral to propose appendages. It will suggest them when it sees the need.

## Next Steps

1. **Deploy:** Copy `cerebral-agent.md` to `.opencode/` in your repository
2. **Bootstrap:** Ask your first question and follow the interview
3. **Evolve:** Let your agent specialize for your domain
4. **Iterate:** Continue refining as you learn more

---

**Questions?** Open a discussion in the public repository or check the main README.md for support options.

**Ready?** Your thinking partner awaits. 🧠

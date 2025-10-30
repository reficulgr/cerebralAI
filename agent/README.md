# The Cerebral Agent

This folder contains the actual Cerebral Agent that you deploy to your repositories.

## What's in Here?

- **cerebral-agent.md** — The agent file itself. Copy this to `.opencode/cerebral-agent.md` in any repository.

## How to Use

### Single File Deployment

```bash
# In your new repository
mkdir -p .opencode
cp cerebral-agent.md .opencode/cerebral-agent.md
git add .opencode/cerebral-agent.md
git commit -m "Add Cerebral Agent"
```

### First Interaction

Once deployed, invoke the agent with any question about your project:

```
"Help me organize this repository better."
```

The agent will:
1. Scan your repository structure
2. Interview you about your goals and domain
3. Read your prioritized files
4. Evolve its understanding to specialize for your project

## For Public Distribution

When creating a public open-source repository for Cerebral:

1. Copy `cerebral-agent.md` to the repo root
2. Include all documentation files (README.md, PHILOSOPHY.md, CONTRIBUTING.md, etc.)
3. Create an `appendages/` directory for community-contributed specialized agents
4. Create a `docs/` directory with additional guides

See the parent directory for full productization structure.

## See Also

- [README.md](../README.md) — Overview of Cerebral Agent
- [PHILOSOPHY.md](../PHILOSOPHY.md) — The thinking behind the design
- [GETTING_STARTED.md](GETTING_STARTED.md) — Detailed guide to your first interaction

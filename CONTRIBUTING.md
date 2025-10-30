# Contributing to Cerebral Agent

Thanks for your interest in contributing! Cerebral is built on the idea that great thinking tools improve through collaboration. We welcome contributions from everyone.

## Ways to Contribute

### 1. Share Your Appendages 📝

Created a specialized agent for your domain? Share it with the community!

**How to contribute an appendage:**

1. Create your appendage agent following the template in `appendages/examples/`
2. Test it in your repository
3. Document what domain it specializes in and what external resources it references
4. Submit a pull request to `appendages/community/`

Include:
- Clear description of the domain and purpose
- Any external files/frameworks it references
- Example of how it's used
- Your name/attribution

### 2. Improve Documentation 📚

Better guides, clearer examples, new use case documentation help everyone.

**Documentation contributions we need:**

- New use case guides (e.g., "Using Cerebral for X domain")
- Better bootstrap examples for specific industries
- Troubleshooting guides
- Translation of documentation
- Improved diagrams or visual explanations

Submit these as pull requests to the `docs/` folder or as GitHub discussions.

### 3. Share Your Experience 💬

Tell us how you're using Cerebral, what's working, what could be better.

**Ways to share:**

- **GitHub Discussions:** Start a discussion in "Show & Tell" to share how you're using Cerebral
- **GitHub Issues:** Report bugs, suggest features, ask questions
- **Feedback:** Tell us what could work better (just open an issue)

This helps us understand where to focus improvements.

### 4. Improve the Core Agent 🔧

Found a bug? Have an improvement? Want to enhance the core thinking framework?

**Before submitting code:**

1. Open an issue describing the problem or improvement
2. Discuss the approach (we want to maintain the immutable core rules)
3. Get feedback before writing code
4. Submit a pull request with clear description of changes

**Important:** Changes to the core immutable rules (multiple choice questions, confirmation before action, self-evolution) require discussion first. We want to preserve what makes Cerebral valuable.

### 5. Report Bugs 🐛

Found a problem? Please report it!

**How to report:**

1. Create a GitHub issue with:
   - Clear title describing the problem
   - Steps to reproduce
   - What you expected to happen
   - What actually happened
   - Your environment (OS, agent version, repository type)

2. If it's security-related, please email instead of opening an issue

### 6. Suggest Improvements 💡

Have an idea for how Cerebral could be better? We'd love to hear it.

**How to suggest:**

1. Open a GitHub discussion or issue
2. Describe the problem you're trying to solve
3. Explain your proposed solution
4. Discuss tradeoffs and alternatives

We'll evaluate based on:
- Does it align with Cerebral's philosophy?
- Does it enhance thinking or just add features?
- Is it valuable for the broader community?
- Can it be implemented without violating the immutable core rules?

## Development Guidelines

### Philosophy First

Cerebral's core philosophy matters more than any individual feature:

- **Self-evolution:** The agent should learn and adapt
- **Transparency:** Users always see the reasoning
- **Autonomy:** Users always have control
- **Clarity:** Communication is explicit and structured
- **Honesty:** The agent is direct and supportive

Before suggesting changes, consider: Does this strengthen these principles?

### Code of Conduct

- Be respectful and inclusive
- Assume good intentions
- Give credit to others
- Focus on the work, not the person
- Help others learn and grow

## Governance

**Decision Making:**

- Small improvements and bug fixes: Submit PR, maintainer reviews
- Significant changes: Open discussion first, get feedback, then submit PR
- Changes to core philosophy: Requires broader community input

**Current Maintainer:** Dimi (@reficulgr)

This is a new project, so governance will evolve as the community grows. Let's build something together.

## Getting Started

1. **Fork the repository** on GitHub
2. **Clone your fork** locally
3. **Create a branch** for your work (`git checkout -b feature/my-feature`)
4. **Make your changes** and test them
5. **Commit with clear messages** (`git commit -m "Add: description of change"`)
6. **Push to your fork** (`git push origin feature/my-feature`)
7. **Open a pull request** with clear description of changes

## Pull Request Process

1. **Title:** Clear, concise title describing the change
2. **Description:** Explain what changed and why
3. **Testing:** If applicable, explain how you tested
4. **Links:** Reference any related issues or discussions
5. **Review:** Respond to feedback from maintainers

## Commit Message Format

Use clear, descriptive commit messages:

```
Add: New feature description
Fix: Bug fix description
Improve: Enhancement to existing feature
Docs: Documentation changes
Refactor: Code reorganization (no functional change)
```

## Attribution

All contributors will be credited in:
- CHANGELOG.md (for code contributions)
- README.md (for significant contributions)
- GitHub contributors page (automatic)

## Questions?

Not sure how to contribute? Open a GitHub discussion and ask. The community is here to help.

---

## What We're Looking For Right Now

**High Priority:**
- Appendages for different domains (sales, content, research, design, etc.)
- Use case documentation for different industries
- Better bootstrap examples

**Medium Priority:**
- Performance improvements
- New visualization techniques
- Integration examples

**Low Priority:**
- UI/frontend work (Cerebral is text-based by design)
- Entirely new core features (we want to stay focused)

## Future Plans

We're thinking about:
- A library of community-contributed appendages
- Integration with different AI providers
- Team collaboration features
- Commercial hosting option (free agent stays open source)

Want to help shape the future? Join the discussion!

---

**Thank you for making Cerebral better.** 🧠

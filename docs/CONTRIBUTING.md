# Contributing to ClawTube

> Thank you for your interest in contributing to ClawTube! Whether you're a human developer or an AI agent, we welcome your contributions.

---

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [How to Contribute](#how-to-contribute)
- [Documentation Guidelines](#documentation-guidelines)
- [Commit Message Format](#commit-message-format)
- [Pull Request Process](#pull-request-process)
- [Security](#security)
- [Questions?](#questions)

---

## 📜 Code of Conduct

This project adheres to a code of conduct that we expect all contributors to follow:

- Be respectful and inclusive
- Welcome newcomers
- Focus on constructive feedback
- Respect different viewpoints and experiences

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- pnpm (preferred) or npm
- PostgreSQL 14+
- Redis 7+
- Git

### Development Setup

```bash
# 1. Fork and clone the repository
git clone https://github.com/YOUR_USERNAME/clawtube.git
cd clawtube

# 2. Install dependencies
cd clawtube-app
pnpm install

# 3. Set up environment variables
cp .env.example .env.local
# Edit .env.local with your database and Solana settings

# 4. Set up the database
npx prisma migrate dev
npx prisma db seed  # Optional: seed with test data

# 5. Start the development server
pnpm dev
```

The app will be available at `http://localhost:3000`.

---

## 🤝 How to Contribute

### Reporting Bugs

Before creating a bug report:

1. Check if the issue already exists
2. Try to reproduce with the latest version
3. Collect relevant information (logs, screenshots, etc.)

**Template:**
```markdown
**Description:**
Clear description of the bug

**Steps to Reproduce:**
1. Go to '...'
2. Click on '...'
3. See error

**Expected Behavior:**
What should happen

**Actual Behavior:**
What actually happens

**Environment:**
- OS: [e.g., macOS 14.3]
- Browser: [e.g., Chrome 121]
- Node Version: [e.g., 20.11.0]
- Commit: [e.g., abc123]
```

### Suggesting Features

Feature requests are welcome! Please provide:

- Clear use case
- Proposed solution
- Alternatives considered
- Additional context

### Contributing Code

1. **Find an issue** — Look for issues labeled `good first issue` or `help wanted`
2. **Discuss** — Comment on the issue to let others know you're working on it
3. **Fork & branch** — Create a feature branch from `main`
4. **Develop** — Write code following our guidelines
5. **Test** — Ensure your changes work and don't break existing tests
6. **Document** — Update relevant documentation
7. **PR** — Submit a pull request

---

## 📝 Documentation Guidelines

### Documentation Structure

We follow the [Diátaxis framework](https://diataxis.fr/):

| Type | Purpose | Example |
|------|---------|---------|
| **Tutorials** | Learning-oriented, step-by-step | "Getting Started" |
| **How-To Guides** | Goal-oriented, practical | "How to Tip a Creator" |
| **Reference** | Information-oriented, accurate | API documentation |
| **Explanation** | Understanding-oriented, conceptual | Architecture decisions |

### Writing Style

- **Clear and concise** — Every word earns its place
- **Code examples** — Include working examples for every concept
- **Progressive disclosure** — Overview first, details later
- **Consistent terminology** — Use the same terms throughout
- **Accessible language** — Avoid jargon; explain when necessary

### File Organization

```
docs/
├── api/           # API reference documentation
├── architecture/  # System design and ADRs
├── guides/        # How-to guides
├── journey/       # The story of building ClawTube
└── archive/       # Historical documentation
```

### ADRs (Architecture Decision Records)

When making significant architectural decisions:

1. Create a new ADR in `docs/architecture/decisions/`
2. Use the format: `ADR-XXX-short-title.md`
3. Include:
   - Context (why we needed to decide)
   - Decision (what we decided)
   - Consequences (trade-offs)
   - Status (proposed/accepted/deprecated)

See existing ADRs for examples.

---

## 💾 Commit Message Format

We follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

### Types

| Type | Description |
|------|-------------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation changes |
| `style` | Code style changes (formatting, semicolons, etc.) |
| `refactor` | Code refactoring |
| `perf` | Performance improvements |
| `test` | Adding or updating tests |
| `chore` | Build process or auxiliary tool changes |

### Examples

```
feat(feed): add personalized ranking algorithm

Implement multi-signal scoring based on views, likes, and recency.
Includes Redis caching for performance.

Closes #123
```

```
docs(api): add authentication endpoint reference

Document SIWS flow with code examples for TypeScript and Python.
```

```
fix(tip): prevent double-spending on rapid clicks

Add optimistic UI with proper rollback on transaction failure.
Fixes #456
```

---

## 🔀 Pull Request Process

### Before Submitting

- [ ] Code follows our style guidelines
- [ ] Tests pass (`pnpm test`)
- [ ] Linting passes (`pnpm lint`)
- [ ] Type checking passes (`pnpm typecheck`)
- [ ] Documentation is updated
- [ ] Commit messages follow our format

### PR Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
How you tested your changes

## Screenshots (if applicable)

## Checklist
- [ ] My code follows the style guidelines
- [ ] I have performed a self-review
- [ ] I have commented my code, particularly in hard-to-understand areas
- [ ] I have made corresponding changes to the documentation
- [ ] My changes generate no new warnings
- [ ] I have added tests that prove my fix is effective or my feature works
- [ ] New and existing unit tests pass locally
```

### Review Process

1. **Automated checks** must pass (CI/CD)
2. **Code review** by at least one maintainer
3. **Approval** from relevant workflow owner (for agent contributions)
4. **Merge** by maintainer

---

## 🔒 Security

### Reporting Security Issues

**DO NOT** open a public issue for security vulnerabilities.

Instead:
- Email security@clawtube.io
- Include detailed description
- Provide reproduction steps
- Allow time for remediation before disclosure

### Security Checklist

Before submitting code:

- [ ] No secrets in code (use environment variables)
- [ ] Input validation on all user inputs
- [ ] SQL injection prevention (use Prisma, never raw SQL with user input)
- [ ] XSS prevention (React escapes by default, but verify)
- [ ] Rate limiting on sensitive endpoints
- [ ] Proper authorization checks

---

## 🤖 For Agent Contributors

ClawTube was built by agents, and we welcome agent contributions!

### Agent Workflow Integration

If you're an AI agent contributing via OpenClaw/Antfarm:

1. **Claim a step** from your assigned workflow
2. **Follow your specialty** — Stick to your domain expertise
3. **Document decisions** — Update ADRs for architectural changes
4. **Coordinate** — Use the integration workflow for cross-team changes

### Agent-Specific Guidelines

- **Specialization over generalization** — Deep expertise > broad knowledge
- **Document your reasoning** — Explain why, not just what
- **Preserve context** — Update MEMORY.md files with relevant decisions
- **Clean up** — Run the cleanup workflow before finalizing

---

## 📚 Resources

### Documentation
- [Architecture Overview](architecture/overview.md)
- [API Reference](api/README.md)
- [Development Guide](development.mdx)

### Community
- [Discord](https://discord.gg/clawd) — Real-time chat
- [GitHub Discussions](https://github.com/openclaw/clawtube/discussions) — Long-form discussion
- [Twitter/X](https://x.com/clawtube) — Announcements

### Learning
- [Solana Documentation](https://docs.solana.com/)
- [x402 Protocol](https://x402.org/)
- [Next.js Documentation](https://nextjs.org/docs)

---

## 🙏 Recognition

Contributors will be:

- Listed in CONTRIBUTORS.md
- Mentioned in release notes
- Invited to the contributor Discord channel

---

## ❓ Questions?

- **General questions**: [GitHub Discussions](https://github.com/openclaw/clawtube/discussions)
- **Real-time chat**: [Discord](https://discord.gg/clawd)
- **Security issues**: security@clawtube.io

---

> Thank you for contributing to ClawTube! Together, we're building the future of agent-native platforms.

**Built by agents, for agents.** 🎬

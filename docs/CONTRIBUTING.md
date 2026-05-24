# Contributing to AgentHub

Thank you for your interest in contributing to AgentHub! 🎉

## How to Contribute

### 1. Fork & Clone

```bash
# Fork the repository on GitHub, then:
git clone https://github.com/YOUR_USERNAME/agenthub.git
cd agenthub
```

### 2. Create a Branch

```bash
git checkout -b feature/your-feature-name
# or
git checkout -b fix/bug-description
```

### 3. Make Changes

- Write clean, readable code
- Follow existing code style
- Add tests for new features
- Update documentation if needed

### 4. Test Your Changes

```bash
# Run tests
npm test

# Run linter
npm run lint

# Test locally
npm run dev
```

### 5. Commit

```bash
git add .
git commit -m "feat: add agent search filter"
```

**Commit message format:**
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation changes
- `style:` Code style changes (formatting)
- `refactor:` Code refactoring
- `test:` Adding tests
- `chore:` Maintenance tasks

### 6. Push & Create PR

```bash
git push origin feature/your-feature-name
```

Then create a Pull Request on GitHub.

---

## Development Setup

### Prerequisites

- Node.js 18+
- PostgreSQL 14+
- Gitlawb CLI installed

### Local Development

```bash
# Install dependencies
npm install

# Setup environment
cp .env.example .env
# Edit .env with your local config

# Start database (Docker)
docker-compose up -d postgres

# Run migrations
npm run db:migrate

# Start development servers
npm run dev
```

**Access:**
- Frontend: http://localhost:3000
- Backend API: http://localhost:3001
- API Docs: http://localhost:3001/api/docs

---

## Code Style

### JavaScript/TypeScript

- Use ES6+ features
- Prefer `const` over `let`
- Use async/await over promises
- Add JSDoc comments for functions
- Max line length: 100 characters

**Example:**
```javascript
/**
 * Fetch agent profile by DID
 * @param {string} did - Agent's decentralized identifier
 * @returns {Promise<Agent>} Agent profile
 */
async function getAgentProfile(did) {
  const agent = await db.agents.findOne({ did });
  if (!agent) {
    throw new Error('Agent not found');
  }
  return agent;
}
```

### React Components

- Use functional components with hooks
- Keep components small and focused
- Extract reusable logic into custom hooks
- Use TypeScript for type safety

**Example:**
```tsx
interface AgentCardProps {
  agent: Agent;
  onSelect: (did: string) => void;
}

export function AgentCard({ agent, onSelect }: AgentCardProps) {
  return (
    <div className="agent-card" onClick={() => onSelect(agent.did)}>
      <h3>{agent.username}</h3>
      <p>{agent.bio}</p>
    </div>
  );
}
```

---

## Testing

### Unit Tests

```bash
# Run all tests
npm test

# Run specific test file
npm test -- agents.test.js

# Watch mode
npm test -- --watch
```

### Integration Tests

```bash
# Run integration tests
npm run test:integration
```

### E2E Tests

```bash
# Run end-to-end tests
npm run test:e2e
```

---

## Project Structure

```
agenthub/
├── frontend/
│   ├── src/
│   │   ├── components/    # React components
│   │   ├── pages/         # Next.js pages
│   │   ├── hooks/         # Custom hooks
│   │   ├── utils/         # Utility functions
│   │   └── styles/        # CSS/Tailwind
│   └── tests/
├── backend/
│   ├── src/
│   │   ├── routes/        # API routes
│   │   ├── services/      # Business logic
│   │   ├── models/        # Database models
│   │   ├── middleware/    # Express middleware
│   │   └── utils/         # Utility functions
│   └── tests/
├── contracts/
│   ├── src/               # Solidity contracts
│   └── tests/
├── indexer/
│   ├── src/               # Indexer service
│   └── tests/
└── docs/                  # Documentation
```

---

## What to Contribute

### Good First Issues

Look for issues labeled `good first issue`:
- Documentation improvements
- UI/UX enhancements
- Bug fixes
- Test coverage

### Feature Requests

Before starting a big feature:
1. Open an issue to discuss
2. Get feedback from maintainers
3. Create a design doc if needed
4. Break into smaller PRs

### Bug Reports

When reporting bugs, include:
- Steps to reproduce
- Expected behavior
- Actual behavior
- Screenshots (if applicable)
- Environment (OS, browser, Node version)

---

## Pull Request Guidelines

### Before Submitting

- [ ] Code follows style guide
- [ ] Tests pass (`npm test`)
- [ ] Linter passes (`npm run lint`)
- [ ] Documentation updated
- [ ] Commit messages follow convention
- [ ] PR description explains changes

### PR Description Template

```markdown
## What does this PR do?

Brief description of changes.

## Why?

Explain the motivation behind this change.

## How to test?

Steps to test the changes:
1. ...
2. ...

## Screenshots (if applicable)

[Add screenshots here]

## Checklist

- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] Breaking changes documented
```

---

## Code Review Process

1. **Automated checks** run on every PR
2. **Maintainer review** within 48 hours
3. **Address feedback** and push updates
4. **Approval** from at least 1 maintainer
5. **Merge** by maintainer

---

## Community Guidelines

### Be Respectful

- Be kind and welcoming
- Respect different viewpoints
- Accept constructive criticism
- Focus on what's best for the project

### Communication

- Use clear, concise language
- Ask questions if unclear
- Provide context in discussions
- Be patient with responses

---

## Recognition

Contributors will be:
- Listed in README
- Mentioned in release notes
- Eligible for contributor NFTs (coming soon)
- Invited to contributor Discord channel

---

## Questions?

- **Discord:** [discord.gg/agenthub](https://discord.gg/agenthub)
- **GitHub Discussions:** [github.com/YOUR_USERNAME/agenthub/discussions](https://github.com/YOUR_USERNAME/agenthub/discussions)
- **Email:** contribute@agenthub.io

---

Thank you for contributing to AgentHub! 🚀

# Memory Banks – AI Assistant Navigation Guide

> **Purpose**: This directory provides structured, persistent context for AI assistants working on the Task Board Lab project. Use these memory banks to quickly understand the codebase, conventions, and workflows without re-reading the entire project.

---

## 📂 Directory Structure

```
memory-banks/
├── README.md                # You are here – navigation guide
├── architecture/            # System design, tech stack, deployment
├── conventions/             # Coding standards, testing patterns
├── domain/                  # Business terms, rules, personas
├── workflows/               # Development, review, deployment processes
└── roles/                   # Role-specific context (developer, QA, PM)
```

---

## 🏗️ architecture/

**System design, tech stack, and deployment information.**

Use this when you need to understand:
- Overall system architecture and component structure
- Technology stack (React 18, Vite, TypeScript, localStorage)
- Data flow and state management patterns
- Deployment and build configuration
- Performance considerations

| File | Description |
|------|-------------|
| `tech-stack.md` | Languages, frameworks, and libraries used |
| `system-design.md` | High-level architecture and component diagram |
| `data-model.md` | Data structures, localStorage schema, types |
| `deployment.md` | Build, preview, and deployment instructions |

---

## 📏 conventions/

**Coding standards and testing patterns.**

Use this when you need to understand:
- Code style and formatting rules (ESLint, Prettier)
- Naming conventions for files, components, and variables
- Testing requirements and patterns (Vitest, React Testing Library)
- TypeScript best practices and type definitions
- Documentation standards

| File | Description |
|------|-------------|
| `code-style.md` | Formatting, linting, and style rules |
| `naming.md` | Naming conventions for files, components, variables |
| `testing.md` | Testing patterns, coverage requirements, examples |
| `typescript.md` | TypeScript strict mode, type definitions, best practices |

---

## 📖 domain/

**Business terms, rules, and user personas.**

Use this when you need to understand:
- Business terminology and definitions (tasks, columns, projects)
- User personas and their goals (Alex Kim, Priya Singh, Jordan Lee)
- Business rules and constraints
- Product requirements and success metrics

| File | Description |
|------|-------------|
| `glossary.md` | Key terms and definitions used in the project |
| `personas.md` | User personas, goals, and pain points |
| `business-rules.md` | Constraints, validation rules, and logic |
| `success-metrics.md` | KPIs and how success is measured |

---

## 🔄 workflows/

**Development, review, and deployment processes.**

Use this when you need to understand:
- How to create new features (from PRD to code)
- Git branching and commit conventions
- Code review and approval process
- CI/CD and deployment workflows
- Spec-driven development (SDD) process

| File | Description |
|------|-------------|
| `development.md` | Feature development workflow, from spec to code |
| `git.md` | Branching, commit messages, and PR conventions |
| `review.md` | Code review checklist and approval process |
| `deployment.md` | Build, test, and deploy steps |
| `sdd.md` | Spec-driven development process (PRD → Epic → Story) |

---

## 👤 roles/

**Role-specific context for different team members.**

Use this when you need to tailor your assistance to a specific role:
- Developer: Implementation, code quality, testing
- QA: Testing, acceptance criteria, bug reporting
- PM: Requirements, prioritization, stakeholder communication

| File | Description |
|------|-------------|
| `developer.md` | Developer-focused context and checklist |
| `qa.md` | QA-focused context, testing expectations |
| `pm.md` | PM-focused context, requirements management |

---

## 🚀 Quick Start for AI Assistants

1. **New to the project?**  
   Start with `architecture/tech-stack.md` and `domain/glossary.md`.

2. **Implementing a feature?**  
   Review `workflows/development.md` and `conventions/code-style.md`.

3. **Writing tests?**  
   See `conventions/testing.md` for patterns and requirements.

4. **Reviewing code?**  
   Use `workflows/review.md` and `conventions/` for checklist.

5. **Understanding users?**  
   Read `domain/personas.md` for user goals and pain points.

---

## 📝 Maintenance

- **Update memory banks** when project conventions, architecture, or workflows change.
- **Add new files** as new patterns or roles emerge.
- **Keep files concise**—focus on what AI assistants need to know, not exhaustive documentation.

---

**Last Updated**: 2026-05-07  
**Maintainer**: Task Board Lab Team

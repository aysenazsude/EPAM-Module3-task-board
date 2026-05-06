# Development Workflow – Task Board Lab

> **Purpose**: This document defines the development workflow for the Task Board Lab project, from idea to production. It covers the development process, branching strategy, pull request process, testing strategy, and deployment procedures.

---

## 1. Development Process (Idea to Production)

### Overview

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│    Idea     │ →  │    Spec     │ →  │  Implement  │ →  │   Review    │ →  │   Deploy    │
│  (Request)  │    │ (PRD/Story) │    │   (Code)    │    │  (PR/Test)  │    │ (Production)│
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
```

### Step-by-Step Process

| Step | Action | Output | Owner |
|------|--------|--------|-------|
| **1. Idea** | Capture feature request or bug report | Issue or discussion | Anyone |
| **2. Spec** | Write PRD, Epic, or Story in `specs/` | `specs/stories/BOARD-###-*.md` | PM / Developer |
| **3. Branch** | Create feature branch from `develop` | `feature/BOARD-###-description` | Developer |
| **4. Implement** | Write code, tests, and docs | Code in `src/`, tests in `__tests__/` | Developer |
| **5. Test** | Run lint, type-check, and tests locally | All checks pass | Developer |
| **6. PR** | Open pull request to `develop` | PR with checklist completed | Developer |
| **7. Review** | Code review and approval | Approved PR | Reviewer |
| **8. Merge** | Merge PR to `develop` | Code in `develop` branch | Developer |
| **9. Release** | Merge `develop` to `main`, tag release | Production build | Maintainer |
| **10. Deploy** | Deploy `dist/` to static host | Live at production URL | CI/CD or Maintainer |

---

## 2. Branching Strategy: Git Flow

### Branch Types

| Branch | Purpose | Lifetime | Naming Convention |
|--------|---------|----------|-------------------|
| `main` | Production-ready code | Permanent | `main` |
| `develop` | Integration branch for features | Permanent | `develop` |
| `feature/*` | New features or enhancements | Temporary | `feature/BOARD-###-short-description` |
| `bugfix/*` | Bug fixes for develop | Temporary | `bugfix/BOARD-###-short-description` |
| `hotfix/*` | Urgent fixes for production | Temporary | `hotfix/BOARD-###-short-description` |
| `release/*` | Release preparation | Temporary | `release/vX.Y.Z` |

### Branching Diagram

```
main        ────●────────────────────●────────────────●────
                 ↑                    ↑                ↑
release         │   ────●────●────   │                │
                 ↑       ↑            ↑                ↑
develop     ────●────●────●────●────●────●────●────●────●────
                 ↑    ↑    ↑    ↑         ↑    ↑
feature          └────┘    └────┘         └────┘
```

### Workflow Rules

1. **Never commit directly to `main` or `develop`.**
2. **All features start from `develop`:**
   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b feature/BOARD-001-add-task-form
   ```
3. **All PRs target `develop` (except hotfixes).**
4. **Releases merge `develop` → `main` and are tagged:**
   ```bash
   git checkout main
   git merge develop
   git tag -a v1.0.0 -m "Release v1.0.0"
   git push origin main --tags
   ```
5. **Hotfixes branch from `main`, merge to both `main` and `develop`:**
   ```bash
   git checkout main
   git checkout -b hotfix/BOARD-042-fix-critical-bug
   # ... fix and commit ...
   git checkout main && git merge hotfix/BOARD-042-fix-critical-bug
   git checkout develop && git merge hotfix/BOARD-042-fix-critical-bug
   ```

---

## 3. Pull Request Process

### PR Creation Checklist

Before opening a PR, ensure:

- [ ] Branch is up to date with `develop`
- [ ] All code follows [Coding Standards](../conventions/coding-standards.md)
- [ ] TypeScript compiles with no errors (`npm run type-check`)
- [ ] ESLint passes (`npm run lint`)
- [ ] Prettier formatting applied (`npm run format`)
- [ ] All tests pass (`npm run test`)
- [ ] Test coverage meets requirements (≥80% for new code)
- [ ] Story ID is referenced in branch name and commits
- [ ] PR description includes:
  - Summary of changes
  - Link to Story/Epic
  - Screenshots (if UI change)
  - Testing notes

### PR Template

```markdown
## Summary
[Brief description of what this PR does]

## Related Issue/Story
- Closes BOARD-###

## Changes
- [Change 1]
- [Change 2]
- [Change 3]

## Screenshots (if applicable)
[Attach before/after screenshots]

## Testing
- [ ] Unit tests added/updated
- [ ] Manual testing completed
- [ ] Tested on Chrome, Firefox, Safari, Edge

## Checklist
- [ ] TypeScript compiles
- [ ] ESLint passes
- [ ] Prettier applied
- [ ] Tests pass
- [ ] Coverage ≥80% for new code
- [ ] Documentation updated (if needed)
```

### Code Review Checklist (Reviewer)

| Category | Check |
|----------|-------|
| **Correctness** | Does the code do what the Story requires? |
| **Type Safety** | No `any` types; all props/state typed |
| **Code Style** | Follows naming conventions and file structure |
| **Readability** | Code is clear; complex logic is commented |
| **Testing** | Tests cover happy path and edge cases; ≥80% coverage |
| **Performance** | No unnecessary re-renders; efficient localStorage usage |
| **Accessibility** | UI changes meet WCAG 2.1 AA |
| **Security** | No sensitive data in code; localStorage validated |
| **Documentation** | JSDoc for exported functions; README updated if needed |

### Review Outcomes

| Outcome | Action |
|---------|--------|
| **Approved** | Merge to `develop` |
| **Changes Requested** | Address feedback, push updates, re-request review |
| **Rejected** | Discuss with reviewer; close PR if not viable |

---

## 4. Testing Strategy

### Testing Stack

| Tool | Purpose |
|------|---------|
| **Vitest** | Unit and integration tests |
| **React Testing Library** | Component tests |
| **ESLint** | Static analysis |
| **TypeScript** | Type checking |

### Test Types

| Type | Scope | Location | Example |
|------|-------|----------|---------|
| **Unit** | Single function/hook | `src/__tests__/utils/`, `src/__tests__/hooks/` | `validation.test.ts` |
| **Component** | Single React component | `src/__tests__/components/` | `TaskCard.test.tsx` |
| **Integration** | Multiple components/hooks | `src/__tests__/integration/` | `TaskBoard.integration.test.tsx` |

### Coverage Requirements

| Scope | Minimum Coverage |
|-------|------------------|
| **New code** | ≥80% |
| **Critical paths** (CRUD, persistence) | ≥90% |
| **Overall project** | ≥70% (target) |

### Running Tests

```bash
# Run all tests
npm run test

# Run tests with coverage
npm run test:coverage

# Run tests in watch mode
npm run test -- --watch

# Run specific test file
npm run test -- src/__tests__/components/TaskCard.test.tsx
```

### What to Test

| Always Test | Don't Over-Test |
|-------------|-----------------|
| Business logic (hooks, utils) | Styling details |
| User interactions (click, submit) | Third-party libraries |
| Edge cases (empty, error) | Internal implementation |
| localStorage read/write | React internals |
| Accessibility (keyboard, ARIA) | |

### Example Test

```tsx
import { describe, it, expect, vi } from 'vitest';
import { render, screen, fireEvent } from '@testing-library/react';
import { TaskCard } from '../../components/TaskCard';

const mockTask = {
  id: '1',
  title: 'Test Task',
  description: 'Description',
  status: 'todo',
  projectId: 'p1',
  createdAt: '2026-05-07T00:00:00Z',
  updatedAt: '2026-05-07T00:00:00Z',
};

describe('TaskCard', () => {
  it('renders task title', () => {
    render(<TaskCard task={mockTask} onEdit={vi.fn()} onDelete={vi.fn()} />);
    expect(screen.getByText('Test Task')).toBeInTheDocument();
  });

  it('calls onEdit when edit button is clicked', () => {
    const onEdit = vi.fn();
    render(<TaskCard task={mockTask} onEdit={onEdit} onDelete={vi.fn()} />);
    fireEvent.click(screen.getByRole('button', { name: /edit/i }));
    expect(onEdit).toHaveBeenCalledWith('1');
  });
});
```

---

## 5. Deployment Process

### Environments

| Environment | Branch | URL | Purpose |
|-------------|--------|-----|---------|
| **Local** | Any | `localhost:5173` | Development |
| **Preview** | PR branch | PR preview URL (if configured) | PR review |
| **Staging** | `develop` | (optional) | Pre-release testing |
| **Production** | `main` | Static host (Vercel/Netlify/GitHub Pages) | Live users |

### Deployment Steps

#### 1. Build

```bash
npm run build
# Output: dist/
```

#### 2. Preview Locally

```bash
npm run preview
# Preview at localhost:4173
```

#### 3. Deploy to Production

**Option A: Manual Deploy (GitHub Pages)**
```bash
npm run build
# Push dist/ to gh-pages branch or use a deploy script
```

**Option B: CI/CD (Vercel/Netlify)**
- Connect repo to Vercel/Netlify
- Set build command: `npm run build`
- Set output directory: `dist`
- Auto-deploys on push to `main`

#### 4. Verify Deployment

- [ ] Production URL loads
- [ ] Board displays correctly
- [ ] Can add, edit, move, delete tasks
- [ ] Data persists after reload
- [ ] No console errors

### Rollback Procedure

If a deployment introduces a critical bug:

#### 1. Identify the Issue
- Check console logs, user reports, or monitoring
- Confirm the issue is in the latest release

#### 2. Rollback Options

**Option A: Revert Commit (Preferred)**
```bash
git checkout main
git revert HEAD
git push origin main
# CI/CD will auto-deploy the reverted version
```

**Option B: Redeploy Previous Release**
```bash
git checkout v1.0.0  # Previous tag
npm run build
# Deploy dist/ manually or push to deploy branch
```

**Option C: Hotfix**
```bash
git checkout main
git checkout -b hotfix/BOARD-###-fix-critical-bug
# ... fix and test ...
git checkout main && git merge hotfix/BOARD-###-fix-critical-bug
git tag -a v1.0.1 -m "Hotfix v1.0.1"
git push origin main --tags
```

#### 3. Communicate
- Notify team/users of the rollback
- Document the issue and resolution

---

## 6. Quick Reference Commands

```bash
# Development
npm run dev                 # Start dev server
npm run build               # Production build
npm run preview             # Preview production build

# Quality Assurance
npm run lint                # Run ESLint
npm run format              # Apply Prettier
npm run type-check          # TypeScript compile check
npm run test                # Run tests
npm run test:coverage       # Run tests with coverage

# Git (Feature Workflow)
git checkout develop && git pull
git checkout -b feature/BOARD-###-description
# ... work ...
git add . && git commit -m "[BOARD-###] Description"
git push origin feature/BOARD-###-description
# Open PR to develop
```

---

## 7. References

- [Coding Standards](../conventions/coding-standards.md)
- [Domain Glossary](../domain/glossary.md)
- [Architecture Overview](../architecture/overview.md)
- [Agents.MD](../../agents.md)
- [PRD: Personal Task Board](../../specs/prds/PRD-personal-task-board.md)

---

**Last Updated**: 2026-05-07  
**Maintainer**: Task Board Lab Team

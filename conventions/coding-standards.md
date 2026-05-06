# Coding Standards – Task Board Lab

> **Purpose**: This document defines coding standards, naming conventions, file structure, code organization, comments, testing, error handling, and quality criteria for AI assistants and developers working on the Task Board Lab project.

---

## 1. Naming Conventions

### Files & Directories

| Type | Convention | Example |
|------|------------|---------|
| **Components** | PascalCase | `TaskBoard.tsx`, `TaskCard.tsx`, `Modal.tsx` |
| **Utilities** | camelCase | `localStorage.ts`, `dateUtils.ts`, `validation.ts` |
| **Types** | PascalCase | `Task.ts`, `User.ts`, `Project.ts` |
| **Constants** | UPPER_SNAKE_CASE | `MAX_TASKS.ts`, `API_URLS.ts`, `UI_CONSTANTS.ts` |
| **Hooks** | camelCase, prefixed with `use` | `useLocalStorage.ts`, `useTasks.ts`, `useProjects.ts` |
| **Context** | PascalCase, suffixed with `Context` | `TaskContext.tsx`, `UIContext.tsx` |
| **Test Files** | Same as source, with `.test.ts(x)` | `TaskBoard.test.tsx`, `useTasks.test.ts` |

### Variables & Functions

| Type | Convention | Example |
|------|------------|---------|
| **Variables** | camelCase | `taskList`, `activeProject`, `isModalOpen` |
| **Constants** | UPPER_SNAKE_CASE | `MAX_TASKS`, `DEFAULT_STATUS` |
| **Functions** | camelCase, verb-first | `addTask()`, `deleteTask()`, `handleSubmit()` |
| **Booleans** | Prefix with `is`, `has`, `should` | `isLoading`, `hasError`, `shouldShowModal` |
| **Event Handlers** | Prefix with `handle` or `on` | `handleClick`, `onSubmit`, `onTaskMove` |

### React Components

| Type | Convention | Example |
|------|------------|---------|
| **Component Name** | PascalCase | `TaskCard`, `TaskBoard`, `Modal` |
| **Props Interface** | `[Component]Props` | `TaskCardProps`, `ModalProps` |
| **State Variables** | camelCase, descriptive | `tasks`, `selectedTask`, `isEditing` |

**Example:**
```tsx
// ✅ Good
interface TaskCardProps {
  task: Task;
  onEdit: (id: string) => void;
  onDelete: (id: string) => void;
}

const TaskCard: React.FC<TaskCardProps> = ({ task, onEdit, onDelete }) => {
  const [isHovered, setIsHovered] = useState(false);
  // ...
};
```

---

## 2. File Structure

### Project Structure

```
src/
├── main.tsx                       # Entry point
├── App.tsx                        # Root component
├── index.css                      # Global styles
│
├── components/                    # Reusable React components
│   ├── TaskBoard/
│   │   ├── TaskBoard.tsx
│   │   ├── TaskBoard.module.css
│   │   └── index.ts
│   ├── TaskCard/
│   │   ├── TaskCard.tsx
│   │   ├── TaskCard.module.css
│   │   └── index.ts
│   └── Modal/
│       ├── Modal.tsx
│       ├── Modal.module.css
│       └── index.ts
│
├── pages/                         # Page-level components
│   ├── Dashboard.tsx
│   └── Settings.tsx
│
├── types/                         # TypeScript type definitions
│   ├── Task.ts
│   ├── User.ts
│   └── index.ts
│
├── hooks/                         # Custom React hooks
│   ├── useLocalStorage.ts
│   ├── useTasks.ts
│   └── index.ts
│
├── utils/                         # Utility functions
│   ├── localStorage.ts
│   ├── dateUtils.ts
│   ├── validation.ts
│   └── index.ts
│
├── context/                       # React Context providers
│   ├── TaskContext.tsx
│   └── UIContext.tsx
│
├── constants/                     # Application constants
│   ├── config.ts
│   └── ui.ts
│
└── __tests__/                     # Test files (mirrors src structure)
    ├── components/
    │   └── TaskCard.test.tsx
    ├── hooks/
    │   └── useTasks.test.ts
    └── utils/
        └── validation.test.ts
```

### Component Folder Structure

Each component should have its own folder:

```
TaskCard/
├── TaskCard.tsx          # Component implementation
├── TaskCard.module.css   # Component styles (CSS Modules)
├── TaskCard.test.tsx     # Component tests (optional, or in __tests__/)
└── index.ts              # Re-export for cleaner imports
```

**Example `index.ts`:**
```ts
export { TaskCard } from './TaskCard';
export type { TaskCardProps } from './TaskCard';
```

---

## 3. Code Organization

### Component Structure

Follow this order within a component file:

1. **Imports** (external, then internal, then relative)
2. **Type definitions** (interfaces, types)
3. **Component definition** (functional component)
4. **Helper functions** (if any, defined inside or outside)
5. **Exports**

**Example:**
```tsx
// 1. Imports
import React, { useState, useEffect } from 'react';
import { useTasks } from '../../hooks/useTasks';
import styles from './TaskCard.module.css';

// 2. Types
interface TaskCardProps {
  task: Task;
  onEdit: (id: string) => void;
}

// 3. Component
export const TaskCard: React.FC<TaskCardProps> = ({ task, onEdit }) => {
  const [isHovered, setIsHovered] = useState(false);

  // Event handlers
  const handleClick = () => {
    onEdit(task.id);
  };

  // Render
  return (
    <div className={styles.card} onClick={handleClick}>
      <h3>{task.title}</h3>
      <p>{task.description}</p>
    </div>
  );
};

// 4. Helper functions (if needed outside component)
// ...

// 5. Exports (if not inline)
```

### Import Order

Group imports in this order, separated by blank lines:

1. **External libraries** (`react`, `react-dom`, etc.)
2. **Internal modules** (`@/hooks`, `@/utils`, etc.)
3. **Relative imports** (`./TaskCard`, `../Modal`, etc.)
4. **Styles** (`./TaskCard.module.css`)

**Example:**
```tsx
// External
import React, { useState } from 'react';

// Internal
import { useTasks } from '@/hooks/useTasks';
import { Task } from '@/types';

// Relative
import { Modal } from '../Modal';

// Styles
import styles from './TaskCard.module.css';
```

---

## 4. Comments & Documentation

### When to Comment

- **Complex logic**: Explain non-obvious code.
- **Why, not what**: Prefer explaining intent over mechanics.
- **TODOs**: Mark incomplete work with `// TODO: [description]`.
- **Edge cases**: Document known limitations or special handling.

### Comment Styles

| Type | Format | Example |
|------|--------|---------|
| **Single-line** | `//` | `// Filter completed tasks` |
| **Multi-line** | `/* ... */` | For longer explanations |
| **JSDoc** | `/** ... */` | For exported functions, types, components |
| **TODO** | `// TODO: ...` | `// TODO: Add error handling` |

### JSDoc for Exported Functions

```ts
/**
 * Adds a new task to the board.
 * @param task - The task object to add.
 * @returns The updated list of tasks.
 */
export function addTask(task: Task): Task[] {
  // ...
}
```

### JSDoc for Components

```tsx
/**
 * Displays a single task card with edit and delete actions.
 * @param task - The task to display.
 * @param onEdit - Callback when edit is triggered.
 * @param onDelete - Callback when delete is triggered.
 */
export const TaskCard: React.FC<TaskCardProps> = ({ task, onEdit, onDelete }) => {
  // ...
};
```

---

## 5. Testing

### Testing Stack

- **Vitest**: Unit and integration tests
- **React Testing Library**: Component tests

### Test File Naming

- Place tests in `src/__tests__/` mirroring the source structure.
- Name test files as `[FileName].test.ts(x)`.

**Example:**
```
src/__tests__/
├── components/
│   └── TaskCard.test.tsx
├── hooks/
│   └── useTasks.test.ts
└── utils/
    └── validation.test.ts
```

### Test Structure

```ts
import { describe, it, expect } from 'vitest';
import { render, screen } from '@testing-library/react';
import { TaskCard } from '../../components/TaskCard';

describe('TaskCard', () => {
  it('renders task title', () => {
    render(<TaskCard task={mockTask} onEdit={vi.fn()} onDelete={vi.fn()} />);
    expect(screen.getByText(mockTask.title)).toBeInTheDocument();
  });

  it('calls onEdit when clicked', () => {
    const onEdit = vi.fn();
    render(<TaskCard task={mockTask} onEdit={onEdit} onDelete={vi.fn()} />);
    screen.getByRole('button', { name: /edit/i }).click();
    expect(onEdit).toHaveBeenCalledWith(mockTask.id);
  });
});
```

### Coverage Requirements

- **Minimum 80% coverage** for new code.
- Focus on business logic, hooks, and critical UI flows.

---

## 6. Error Handling

### General Principles

- **Never swallow errors silently.**
- **Provide user-friendly feedback.**
- **Log errors to console for debugging.**

### localStorage Error Handling

```ts
// ✅ Good
try {
  const data = JSON.parse(localStorage.getItem('tasks') || '[]');
  return data;
} catch (e) {
  console.error('Failed to parse tasks from localStorage', e);
  return []; // Fallback to empty array
}

// ❌ Bad
const data = JSON.parse(localStorage.getItem('tasks')!); // May throw
```

### Component Error Handling

- Use error boundaries for critical UI sections.
- Show user-friendly error messages, not raw errors.

**Example:**
```tsx
const [error, setError] = useState<string | null>(null);

const handleSave = () => {
  try {
    saveTask(task);
  } catch (e) {
    setError('Failed to save task. Please try again.');
    console.error('Save error:', e);
  }
};

return (
  <>
    {error && <div className="error">{error}</div>}
    {/* ... */}
  </>
);
```

---

## 7. TypeScript Standards

### Strict Mode

- **TypeScript strict mode is required** (`"strict": true` in `tsconfig.json`).
- **No `any` types** without explicit justification.

### Type Definitions

- Define all types in `src/types/`.
- Use interfaces for objects, types for unions/aliases.

**Example:**
```ts
// src/types/Task.ts
export interface Task {
  id: string;
  title: string;
  description: string;
  status: 'todo' | 'in-progress' | 'done';
  projectId: string;
  createdAt: string;
  updatedAt: string;
}

export type TaskStatus = Task['status'];
```

### Props and State

- Always type props with an interface.
- Use explicit return types for exported functions.

**Example:**
```tsx
interface TaskCardProps {
  task: Task;
  onEdit: (id: string) => void;
}

export const TaskCard: React.FC<TaskCardProps> = ({ task, onEdit }) => {
  // ...
};
```

---

## 8. Quality Criteria

### Code Review Checklist

Before submitting code for review, ensure:

- [ ] **TypeScript compiles** with no errors.
- [ ] **ESLint passes** (no overrides or suppressions).
- [ ] **Prettier formatting applied**.
- [ ] **All tests pass** (`npm run test`).
- [ ] **No `console.log`** in production code (use `console.error` for errors only).
- [ ] **No `any` types** unless justified with a comment.
- [ ] **Comments added** for complex logic.
- [ ] **Story ID referenced** in commit message.

### Quick Reference Commands

```bash
# Lint code
npm run lint

# Format code
npm run format

# Type-check
npm run type-check

# Run tests
npm run test

# Run tests with coverage
npm run test:coverage
```

### Commit Message Format

```
[STORY-ID] Brief description of change

Example:
[BOARD-001] Implement user login form with email validation

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
```

---

## 9. Summary Table

| Area | Standard |
|------|----------|
| **Component files** | PascalCase, one component per file |
| **Utility files** | camelCase |
| **Types** | PascalCase, in `src/types/` |
| **Hooks** | camelCase, prefixed with `use` |
| **Tests** | `[File].test.ts(x)`, in `src/__tests__/` |
| **TypeScript** | Strict mode, no `any` |
| **Coverage** | Minimum 80% for new code |
| **Commits** | Include story ID |
| **Formatting** | Prettier, ESLint |

---

## 10. References

- [Agents.MD](../../agents.md)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/)
- [React TypeScript Cheatsheet](https://react-typescript-cheatsheet.netlify.app/)
- [Vitest Documentation](https://vitest.dev/)
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/)

---

**Last Updated**: 2026-05-07  
**Maintainer**: Task Board Lab Team

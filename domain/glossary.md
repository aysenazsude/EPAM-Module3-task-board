# Domain Glossary – Task Board Lab

> **Purpose**: This glossary defines key terms specific to the Task Board Lab project. Use this to ensure consistent understanding and communication across AI assistants, developers, and stakeholders.

---

## 1. Task

**Definition**  
A single unit of work to be tracked on the board. Each task has a title, optional description, status, and belongs to a project.

**Context**  
Tasks are the core entity of the application. All user workflows—adding, editing, moving, deleting—operate on tasks. Tasks are persisted in localStorage and displayed as cards on the Kanban board.

**Example Usage**  
- "Alex adds a task titled 'Fix login bug' to the 'To Do' column."
- "Priya moves a task from 'In Progress' to 'Done' using a keyboard shortcut."

**Data Model**  
```typescript
interface Task {
  id: string;
  title: string;
  description: string;
  status: 'todo' | 'in-progress' | 'done';
  projectId: string;
  createdAt: string;
  updatedAt: string;
}
```

---

## 2. Column (Status)

**Definition**  
A vertical grouping on the Kanban board representing a workflow stage. The board has three fixed columns: **To Do**, **In Progress**, and **Done**.

**Context**  
Columns visualize the progress of tasks. Moving a task between columns updates its status and persists the change. Columns are not user-editable in v1.

**Example Usage**  
- "The 'To Do' column contains all tasks not yet started."
- "Dragging a task to the 'Done' column marks it as complete."

**Allowed Values**  
| Column | Status Value | Meaning |
|--------|--------------|---------|
| To Do | `todo` | Task not started |
| In Progress | `in-progress` | Task actively being worked on |
| Done | `done` | Task completed |

---

## 3. Project

**Definition**  
A logical grouping of tasks, representing a distinct body of work (e.g., a client project, a personal goal, or an open source repo). Users can manage 2-3 concurrent projects.

**Context**  
Projects allow users to filter and organize tasks by context. Each task belongs to exactly one project. Projects help solo developers manage multiple workstreams without mixing tasks.

**Example Usage**  
- "Alex filters the board to show only tasks for the 'Client A Website' project."
- "Jordan assigns a new task to the 'OSS Contributions' project."

**Data Model**  
```typescript
interface Project {
  id: string;
  name: string;
  createdAt: string;
}
```

---

## 4. Board

**Definition**  
The main UI view displaying all tasks organized into columns. The board is the primary interface for task management.

**Context**  
The board provides a visual overview of all tasks and their statuses. It supports drag-and-drop and keyboard navigation. The board state is persisted in localStorage and restored on reload.

**Example Usage**  
- "On page load, the board restores all tasks from localStorage."
- "The board updates instantly when a task is moved."

---

## 5. localStorage Persistence

**Definition**  
The mechanism by which all board data (tasks, projects, UI settings) is saved to and loaded from the browser's localStorage API.

**Context**  
Persistence enables offline-first operation and zero backend setup. Data is stored as JSON and restored on app load. All changes are persisted immediately to prevent data loss.

**Example Usage**  
- "After adding a task, it is immediately saved to localStorage."
- "If the user clears browser storage, the board starts empty."

**localStorage Keys**  
| Key | Value Type | Description |
|-----|------------|-------------|
| `tasks` | `Task[]` | Array of all tasks |
| `projects` | `Project[]` | Array of all projects |
| `ui.theme` | `'light' \| 'dark'` | User's theme preference |
| `ui.onboardingComplete` | `boolean` | Whether onboarding has been completed |

---

## 6. Drag-and-Drop

**Definition**  
The interaction pattern allowing users to move tasks between columns by clicking and dragging a task card.

**Context**  
Drag-and-drop is the primary way users change task status. It provides immediate visual feedback and updates localStorage in real time. Accessibility alternatives (keyboard shortcuts) are also supported.

**Example Usage**  
- "Priya drags a task from 'To Do' to 'In Progress' to indicate she's started work."
- "If a task is dropped outside a valid column, it returns to its original position."

---

## 7. Keyboard Shortcuts

**Definition**  
Predefined key combinations that allow users to perform actions (add, edit, move tasks) without using a mouse.

**Context**  
Keyboard shortcuts support power users and accessibility needs. All core workflows can be completed via keyboard alone, meeting WCAG 2.1 AA requirements.

**Example Usage**  
- "Priya presses `N` to open the 'Add Task' modal."
- "Jordan uses arrow keys to navigate between tasks and `Enter` to edit."

**Common Shortcuts (Proposed)**  
| Shortcut | Action |
|----------|--------|
| `N` | Add new task |
| `E` | Edit selected task |
| `D` | Delete selected task |
| `←` / `→` | Move task left/right (change status) |
| `↑` / `↓` | Navigate between tasks |
| `Tab` | Move focus between columns |

---

## Summary Table

| Term | Short Definition |
|------|------------------|
| **Task** | A single unit of work tracked on the board |
| **Column** | A workflow stage (To Do, In Progress, Done) |
| **Project** | A grouping of related tasks |
| **Board** | The main UI displaying all tasks and columns |
| **localStorage Persistence** | Saving/loading data in the browser |
| **Drag-and-Drop** | Moving tasks by clicking and dragging |
| **Keyboard Shortcuts** | Key combos for quick actions |

---

## References

- [PRD: Personal Task Board](../../specs/prds/PRD-personal-task-board.md)
- [Agents.MD](../../agents.md)
- [Coding Standards](../conventions/coding-standards.md)

---

**Last Updated**: 2026-05-07  
**Maintainer**: Task Board Lab Team

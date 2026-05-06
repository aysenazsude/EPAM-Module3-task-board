# Architecture Overview – Task Board Lab

> **Purpose**: This document provides a high-level architecture overview for AI assistants working on the Task Board Lab project. It summarizes system design, tech stack, and deployment strategy, with rationale for key decisions.

---

## 1. System Architecture

### Pattern: Client-Side Monolith (Single Page Application)

The Task Board Lab is a **client-side only, single-page application (SPA)** with no backend. All logic, data, and state are managed in the browser.

| Aspect | Decision | Rationale |
|--------|----------|-----------|
| **Architecture Pattern** | Client-side SPA | Solo developers need a tool that works offline, with zero setup and no server dependencies. |
| **Backend** | None | Eliminates hosting costs, auth complexity, and network latency. All data stays local. |
| **State Management** | React Context API + localStorage | Simple, built-in, and sufficient for single-user, single-device use. |
| **Data Persistence** | localStorage (browser) | Zero configuration, offline-first, and meets the needs of solo developers. |

---

### Key Components

```
┌─────────────────────────────────────────────────────────────┐
│                      Browser (Client)                       │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                    React SPA (Vite)                   │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌──────────────┐   │  │
│  │  │  TaskBoard  │  │  TaskCard   │  │    Modal     │   │  │
│  │  │  (Columns)  │  │  (Items)    │  │  (Add/Edit)  │   │  │
│  │  └─────────────┘  └─────────────┘  └──────────────┘   │  │
│  │         ▲                ▲                ▲           │  │
│  │         └────────────────┼────────────────┘           │  │
│  │                          │                            │  │
│  │  ┌───────────────────────▼───────────────────────┐    │  │
│  │  │         React Context API (State)             │    │  │
│  │  └───────────────────────┬───────────────────────┘    │  │
│  │                          │                            │  │
│  │  ┌───────────────────────▼───────────────────────┐    │  │
│  │  │      localStorage (Persistence Layer)         │    │  │
│  │  └───────────────────────────────────────────────┘    │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

| Component | Responsibility |
|-----------|----------------|
| **TaskBoard** | Renders columns (To Do, In Progress, Done), manages drag-and-drop |
| **TaskCard** | Displays individual task details, supports editing/deletion |
| **Modal** | Handles task creation and editing forms |
| **React Context** | Centralized state for tasks, projects, and UI |
| **localStorage** | Persists all data as JSON; restored on reload |

---

### Core Services

The application is organized into logical service layers that handle specific responsibilities:

```
┌─────────────────────────────────────────────────────────────────────┐
│                         UI Layer (React)                            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌────────────┐  │
│  │  TaskBoard  │  │  TaskCard   │  │    Modal    │  │ Onboarding │  │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └─────┬──────┘  │
│         │                │                │               │         │
│         └────────────────┴────────┬───────┴───────────────┘         │
│                                   ▼                                 │
├─────────────────────────────────────────────────────────────────────┤
│                     State Layer (React Context)                     │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────────┐  │
│  │   TaskContext   │  │  ProjectContext │  │     UIContext       │  │
│  │ (tasks, status) │  │ (projects, filter)│ │ (theme, onboarding) │  │
│  └────────┬────────┘  └────────┬────────┘  └──────────┬──────────┘  │
│           │                    │                      │             │
│           └────────────────────┴──────────┬───────────┘             │
│                                           ▼                         │
├─────────────────────────────────────────────────────────────────────┤
│                      Service Layer (Hooks)                          │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────────────┐    │
│  │   useTasks    │  │  useProjects  │  │   useLocalStorage     │    │
│  │ (CRUD ops)    │  │ (project mgmt)│  │ (persistence helper)  │    │
│  └───────┬───────┘  └───────┬───────┘  └───────────┬───────────┘    │
│          │                  │                      │                │
│          └──────────────────┴──────────┬───────────┘                │
│                                        ▼                            │
├─────────────────────────────────────────────────────────────────────┤
│                   Persistence Layer (localStorage)                  │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │  tasks: Task[]  │  projects: Project[]  │  ui.*: UISettings  │   │
│  └──────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

| Service | Responsibility | Key Operations |
|---------|----------------|----------------|
| **TaskContext** | Manages task state and operations | `addTask`, `updateTask`, `deleteTask`, `moveTask` |
| **ProjectContext** | Manages project state and filtering | `addProject`, `deleteProject`, `setActiveProject` |
| **UIContext** | Manages UI preferences and onboarding | `setTheme`, `completeOnboarding`, `toggleSidebar` |
| **useTasks** | Hook for task CRUD and status changes | Create, read, update, delete tasks; change status |
| **useProjects** | Hook for project management | Create, rename, delete projects; filter by project |
| **useLocalStorage** | Hook for persistence operations | `getItem`, `setItem`, error handling, schema validation |

---

### Communication Flow

All communication in the app is **synchronous and local**—no network calls. Data flows through React Context and is persisted to localStorage.

```
User Action (e.g., Add Task)
         │
         ▼
┌─────────────────────┐
│   UI Component      │  (e.g., Modal → onSubmit)
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│   Context Action    │  (e.g., TaskContext.addTask)
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│   State Update      │  (React state updated)
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│   useLocalStorage   │  (persist to localStorage)
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│   UI Re-render      │  (board updates instantly)
└─────────────────────┘
```

**Key Communication Patterns:**

| Pattern | Description | Example |
|---------|-------------|---------|
| **Context Dispatch** | UI triggers context actions; state updates propagate to all subscribers | `TaskContext.addTask(task)` → all TaskBoard columns re-render |
| **Local Persistence** | Every state change is immediately persisted to localStorage | `setTasks(newTasks)` → `localStorage.setItem('tasks', JSON.stringify(newTasks))` |
| **Hydration on Load** | On app start, state is hydrated from localStorage | `useEffect` in Context loads initial data from localStorage |
| **Export/Import** | User can export/import board data as JSON file | Download/upload JSON triggers full state replacement |

**No External APIs**: All data flows are local. There is no backend, no authentication, and no network communication.

---

## 2. Tech Stack

### Frontend

| Technology | Version | Purpose | Rationale |
|------------|---------|---------|-----------|
| **React** | 18+ | UI framework | Modern, component-based, widely supported |
| **Vite** | Latest | Build tool | Fast builds, HMR, ESM-native |
| **TypeScript** | Strict mode | Type safety | Catches errors at compile time, improves maintainability |
| **CSS Modules / Tailwind** | — | Styling | Scoped, maintainable styles; Tailwind for rapid prototyping |

### Backend

| Technology | Version | Purpose | Rationale |
|------------|---------|---------|-----------|
| **None** | N/A | No server-side logic | Client-side only app; eliminates hosting costs, auth complexity, and network latency |
| **localStorage** | Browser API | Data persistence | Zero configuration, offline-first, browser-native |
| **JSON** | — | Data format | Human-readable, easy to export/import, no serialization overhead |

> **Note**: This is a **client-side only** application. There is no backend server, database, or API. All data is stored locally in the browser's localStorage. This decision supports offline-first use, zero setup, and privacy for solo developers.

### Infrastructure

| Aspect | Technology | Purpose | Rationale |
|--------|------------|---------|-----------|
| **Hosting** | Static (Vercel, Netlify, GitHub Pages) | Serve static assets | No server required; low cost, high availability |
| **CI/CD** | GitHub Actions (optional) | Build, lint, test on PR | Automates quality checks; integrates with GitHub |
| **CDN** | Provided by static host | Fast asset delivery | Vercel/Netlify/GitHub Pages include CDN by default |
| **Domain** | Custom or host subdomain | User access | Optional; static hosts provide free subdomains |
| **SSL/TLS** | Provided by static host | Secure HTTPS | All major static hosts provide free SSL |
| **Monitoring** | Console logging only | Error tracking | No external monitoring; logs to browser console |
| **Database** | None | N/A | All data is localStorage; no external DB |
| **Authentication** | None | N/A | Single-user, no login required |

> **Infrastructure Summary**:  
> - No backend infrastructure to manage.  
> - Deploy static `dist/` folder to any static host.  
> - All data is local to the user's browser.  
> - No secrets, environment variables, or server configuration required.

### State & Data

| Technology | Purpose | Rationale |
|------------|---------|-----------|
| **React Context API** | State management | Simple, built-in, sufficient for single-user app |
| **localStorage** | Data persistence | Offline-first, no backend required, zero setup |
| **JSON** | Data format | Human-readable, easy to export/import |

### Development & Quality

| Tool | Purpose | Rationale |
|------|---------|-----------|
| **ESLint** | Linting | Enforces code standards, catches errors early |
| **Prettier** | Formatting | Consistent code style |
| **Vitest** | Unit testing | Fast, ESM-native, works with Vite |
| **React Testing Library** | Component testing | User-centric testing for React |

### Browser Support

- Latest 2 versions of Chrome, Firefox, Safari, Edge
- ES2020+ JavaScript
- localStorage API required

---

## 3. Deployment

### CI/CD Approach

| Stage | Tool/Approach | Description |
|-------|---------------|-------------|
| **Build** | Vite (`npm run build`) | Produces optimized static assets in `dist/` |
| **Lint/Test** | ESLint, Prettier, Vitest | Runs on every commit/PR |
| **Preview** | Vite (`npm run preview`) | Local preview of production build |
| **Deploy** | Static hosting (Vercel, Netlify, GitHub Pages) | No server required; deploy `dist/` as static site |

### Environments

| Environment | Purpose | URL/Location |
|-------------|---------|--------------|
| **Local** | Development | `localhost:5173` (Vite default) |
| **Preview** | Pre-release testing | `localhost:4173` (Vite preview) |
| **Production** | Live users | Static hosting (e.g., Vercel, Netlify) |

### Deployment Strategy

- **Static Hosting**: Deploy `dist/` folder to any static host (Vercel, Netlify, GitHub Pages).
- **No Backend**: All logic and data are client-side; no server or database deployment needed.
- **Offline-First**: App works without network; all data is local.

---

## 4. Key Architectural Decisions (Summary)

| Decision | Rationale |
|----------|-----------|
| **No backend** | Solo developers want zero setup and offline support. |
| **localStorage for persistence** | Simple, browser-native, no account/login required. |
| **React + Vite** | Fast development, modern tooling, strong ecosystem. |
| **TypeScript strict mode** | Prevents bugs, improves code quality and maintainability. |
| **Static deployment** | Low cost, high availability, easy to host anywhere. |

---

## 5. User Personas & Architectural Impact

| Persona | Key Needs | Architectural Support |
|---------|-----------|----------------------|
| **Alex Kim** (Freelance Web Dev) | Fast task entry, multiple projects | Instant UI, multi-project filtering, localStorage |
| **Priya Singh** (Indie App Creator) | Keyboard-driven, speed | Keyboard shortcuts, fast state updates |
| **Jordan Lee** (OSS Contributor) | Offline, no login | localStorage, no backend, export/import |

---

## 6. Success Metrics & Architectural Alignment

| Metric | Target | Architectural Support |
|--------|--------|----------------------|
| Board loads in <1s with 200 tasks | Performance | Vite, React, localStorage (fast local reads) |
| 90% of users add/move task in 60s | Usability | Simple UI, onboarding, keyboard shortcuts |
| 85%+ retention after 30 days | Value | Offline-first, no account friction |
| <1% data loss bug reports | Reliability | localStorage persistence, export/import |

---

## 7. References

- [PRD: Personal Task Board](../../specs/prds/PRD-personal-task-board.md)
- [Agents.MD](../../agents.md)
- [React Documentation](https://react.dev/)
- [Vite Documentation](https://vitejs.dev/)

---

**Last Updated**: 2026-05-07  
**Maintainer**: Task Board Lab Team

# 🚀 MILESTONE AI
### *Plan Smarter. Collaborate Better. Achieve More.*

**MILESTONE AI** is an advanced, fully functional web application engineered for college and university student teams to plan, organize, collaborate on, and successfully complete academic capstones and research initiatives.

Unlike static mockups, **every single button, form, navigation item, drag-and-drop column, task modal, interactive checklist, real-time chart, and AI assistant query is 100% functional and reactive.**

---

## 🌟 Key Features

### 1. 🧠 Local Rule-Based AI Engine (100% Offline & Zero API Cost)
- **Dynamic Project Health Score (0–100)**: Intelligently calculates health ratings (`EXCELLENT`, `HEALTHY`, `AT RISK`, `CRITICAL`) with factor penalty breakdowns (overdue tasks, critical backlog bottlenecks, velocity).
- **Automated Risk Detection**: Proactively alerts teams to overloaded members (>80% / >100% capacity), imminent milestones with low progress, and blocked prerequisite task chains.
- **Smart Next Task Recommendations**: Ranks tasks by critical path, priority, deadline proximity, and dependency unblocking with human-readable rationale.
- **Interactive AI Project Assistant**: Conversational natural language interface that analyzes real-time project metrics to answer inquiries like *"How is my project doing?"*, *"What should we do next?"*, *"Who has the highest workload?"*, and *"Show all project risks"*.

### 2. 📋 Sprint Kanban Board (HTML5 Drag-and-Drop)
- Visual columns: `BACKLOG`, `TODO`, `IN PROGRESS`, `REVIEW`, `COMPLETED`.
- Smooth card drag-and-drop with dropzone highlights.
- Status update triggers automatic project progress recalculation, dashboard refresh, notification generation, and audit logging.

### 3. 📅 Interactive Project Calendar & Dynamic Deadlines
- Seamless **Month** and **Agenda** views with category pill badges (Meetings, Deadlines, Milestones, Submissions).
- Dynamic countdown calculations (*"Safe (7+ days)"*, *"Approaching (3-6 days)"*, *"Urgent (1-2 days)"*, *"Due today"*, *"Overdue by X days"*).

### 4. 🚩 Milestone Management & Visual Animated Roadmap
- Visual animated delivery roadmap illustrating progression across project lifecycle phases.
- Milestone cards with live linked task completion tracking.

### 5. 👥 Team Workload & Capacity Analyzer
- Directory of team members with avatars, roles, skills, and availability statuses.
- Automatic workload percentage calculation with high-workload alerts (>80%) and task redistribution recommendations.

### 6. 📊 Dynamic Analytics & Velocity Engine
- Interactive Chart.js visualizations: **Tasks by Status** (Doughnut), **Tasks by Priority** (Bar), and **Team Capacity Utilization** (Multi-bar).
- Project velocity tracking (`INCREASING`, `STABLE`, `DECREASING`) with weekly throughput metrics.

### 7. ⌨️ Global Search & Command Palette (`CTRL + K`)
- Instant multi-entity debounced search with highlighted matching text across Projects, Tasks, Members, Milestones, and Resources.
- `CTRL + K` keyboard command palette with hotkey navigation (`N` for New Task, `P` for New Project, `C` for Calendar, `A` for Analytics, `ESC` to close).

### 8. 💾 Centralized LocalStorage Engine & JSON Migration
- Seamless persistence across browser refreshes with structured keys.
- Full workspace **Export to JSON** and **Import from JSON** with structure validation.
- Workspace Reset options (Reload Demo Dataset or Start Blank).

---

## 📁 File & Folder Structure

```text
d:/Milestone ai/
├── index.html                  # Master Single Page Application container
├── css/
│   ├── variables.css           # Design tokens, color palette, glassmorphism, spacing
│   ├── reset.css               # Modern CSS reset
│   ├── base.css                # Typography & base utility classes
│   ├── layout.css              # App shell, sidebar, header, and content containers
│   ├── components.css          # Buttons, cards, badges, modals, drawers, toasts
│   ├── animations.css          # Keyframes, micro-interactions, reduced-motion queries
│   ├── dashboard.css           # Draggable widget styles, stats cards
│   ├── projects.css            # Project cards, filters, workspace header
│   ├── tasks.css               # Task list rows, task drawer, checklist, comments
│   ├── kanban.css              # Drag-and-drop Kanban columns & cards
│   ├── calendar.css            # Month & Agenda calendar views, event pills
│   ├── milestones.css          # Visual animated roadmap & milestone cards
│   ├── team.css                # Member cards, workload bars, skills badges
│   ├── analytics.css           # Chart containers, health gauge breakdown
│   ├── ai.css                  # AI Assistant chat panel & risk cards
│   └── responsive.css          # Responsive breakpoints down to 320px
├── js/
│   ├── app.js                  # Master application orchestrator & bootstrap
│   ├── router.js               # Client-side hash SPA router
│   ├── state.js                # Centralized reactive state store & math engines
│   ├── storage.js              # LocalStorage CRUD, export/import JSON
│   ├── seed.js                 # Rich initial demo dataset (4 projects, 15 members, 40+ tasks)
│   ├── auth.js                 # Demo authentication & student profile manager
│   ├── ai-engine.js            # Local rule-based AI engine & reasoning algorithms
│   ├── dashboard.js            # Intelligent dashboard & draggable widgets
│   ├── projects.js             # Projects list & workspace view with tabs
│   ├── tasks.js                # Task list, slide-over drawer, checklist & comments
│   ├── kanban.js               # Drag-and-Drop Kanban board engine
│   ├── calendar.js             # Interactive calendar & deadline countdown engine
│   ├── milestones.js           # Milestone roadmap & phase progress
│   ├── team.js                 # Team directory & workload calculator
│   ├── resources.js            # Document & asset repository manager
│   ├── activity.js             # Real-time activity logger & feed
│   ├── notifications.js        # Notification center & badge counter
│   ├── analytics.js            # Chart.js analytics engine & velocity meter
│   ├── search.js               # Global multi-entity debounced search
│   ├── command-palette.js      # CTRL + K command center & shortcuts
│   ├── settings.js             # User settings, themes (dark/light), backup/reset
│   ├── ui.js                   # Reusable UI render helpers
│   ├── modal.js                # Accessible modal dialog system
│   ├── toast.js                # Animated toast notifications
│   └── utils.js                # Date formatters, icons library, string helpers
└── README.md                   # Full platform documentation
```

---

## ⚡ Quick Start & Setup Instructions

Because **MILESTONE AI** is built with modern vanilla ES6+ modules and CSS3, it requires zero npm build steps.

### Method 1: Local HTTP Server (Recommended)
Using Python:
```bash
# In the project root directory
python -m http.server 8000
```
Then open `http://localhost:8000` in your web browser.

Official Milestone Ai website: https://milestonea.netlify.app

Using Node.js:
```bash
npx serve .
```

### Method 2: VS Code Live Server
1. Open the project folder in VS Code.
2. Right-click `index.html` and select **"Open with Live Server"**.

---

## 🧠 Rule-Based AI Engine Architecture

The AI layer in `js/ai-engine.js` operates directly on real application state without external API dependencies:

1. **Health Score Algorithm (`calculateProjectHealth`)**:
   $$\text{Score} = 100 - \sum \text{Overdue Penalties} - \sum \text{Critical Backlog Penalties} + \text{Velocity Bonus}$$
   Scores map to `EXCELLENT (90-100)`, `HEALTHY (75-89)`, `AT RISK (50-74)`, and `CRITICAL (0-49)`.

2. **Risk Discovery Engine (`detectRisks`)**:
   - Analyzes tasks where $T_{\text{due}} < \text{Now}$.
   - Scans milestones where Deadline $\le 5\text{ days}$ and Progress $< 50\%$.
   - Flags team members with Workload $\ge 80\%$.
   - Tracks incomplete dependencies blocking downstream execution.

3. **Natural Language Query Engine (`queryAiAssistant`)**:
   - Parses intent patterns and maps them to real computed state attributes, generating tailored Markdown responses with live metrics.

---

## 🧪 Comprehensive Testing Checklist

- [x] **Authentication**: Register, Login, Session Persistence, Edit Student Profile.
- [x] **Projects**: Create, Edit, Filter, Delete, Search, Tab Navigation.
- [x] **Tasks**: Create, Edit, Delete, Checklists, Comments, Dependencies, AI Suggested Priority.
- [x] **Kanban**: HTML5 Drag & Drop, Status Transition, Activity Logging, Notification Emission.
- [x] **Team**: Member directory, Workload calculation, Overload warning alerts.
- [x] **Milestones**: Animated Roadmap path, Phase completion percentage.
- [x] **Calendar**: Month grid, Agenda view, Event scheduler, Deadline countdown labels.
- [x] **Analytics**: Status Doughnut, Priority Bar, Workload Multi-bar charts, Velocity trend.
- [x] **AI Center**: Interactive Assistant chat, Risk alerts, Next task recommendations.
- [x] **Data & Settings**: Dark/Light theme toggle, JSON Export, JSON Import, Reset Workspace.
- [x] **Responsiveness**: Tested on Desktop, Tablet, and Mobile viewports down to 320px.

---

## 🚀 Future Backend & External AI Integration Plan

When upgrading from the frontend demo to a production-scale cloud architecture:
1. **Backend**: Node.js / Express / NestJS with PostgreSQL and Prisma ORM.
2. **Real-time Sync**: WebSockets / Socket.io for live multi-user collaboration.
3. **External LLM Integration**: Connect OpenAI / Anthropic / Gemini API with LangChain / LlamaIndex for automated thesis document generation and embeddings-based PDF Q&A.
4. **Auth**: NextAuth.js / Supabase Auth with university SSO / OAuth2.

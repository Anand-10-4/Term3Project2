# 📚 AI Powered Study Companion — Project Explained

> Everything about this project explained in **simple, easy words** — how it's built, what each file does, and which React concepts are used.

---

## 🏗️ What Is This Project?

This is a **web app** built with **React** that helps students:
- Organize subjects and topics
- Create and track study tasks
- Plan revision sessions
- Use AI to generate summaries, questions, and flashcards

The app runs completely in the browser. No separate server or database required — data is saved in the browser's **localStorage**.

---

## ⚙️ How the Project Is Created

The project was created using **Vite** — a modern tool that sets up a React project quickly.

```bash
npx create-vite@latest ./ --template react
```

This gave us:
- `index.html` — the single HTML page that loads everything
- `src/` — the folder where all React code lives
- `package.json` — the list of libraries we installed

---

## 📁 Folder Structure — What Goes Where

```
src/
├── App.jsx              → The root component, sets up routing
├── main.jsx             → Entry point, renders App into the browser
├── index.css            → Global styles (colors, fonts, layout)
│
├── context/
│   └── StudyContext.jsx  → Global state for subjects/topics/tasks
│
├── hooks/
│   ├── useTasks.js       → Custom hook for task operations
│   ├── useSubjects.js    → Custom hook for subject/topic operations
│   ├── useProgress.js    → Custom hook for progress calculations
│   └── useDebounce.js    → Custom hook for search optimization
│
├── services/
│   └── aiService.js      → Functions that call the Gemini AI API
│
├── utils/
│   └── helpers.js        → Helper functions (date formatting, colors, etc.)
│
├── components/           → Reusable UI pieces
│   ├── Sidebar.jsx / .css
│   ├── Modal.jsx / .css
│   ├── SubjectCard.jsx / .css
│   ├── TaskCard.jsx / .css
│   ├── SearchBar.jsx / .css
│   ├── ProgressChart.jsx / .css
│   └── RevisionList.jsx / .css
│
└── pages/                → Full pages (one per route)
    ├── Dashboard.jsx / .css
    ├── Subjects.jsx / .css
    ├── Tasks.jsx / .css
    ├── Revision.jsx / .css
    └── AITools.jsx / .css
```

---

## ⚛️ React Basics Used — Explained Simply

### 1. 🧩 Components

**What is it?**
A component is just a **JavaScript function that returns HTML-like code** (called JSX). Every piece of the UI (button, card, page) is a component.

**Rule:** Component names always start with a **Capital Letter**.

In our project, `SubjectCard`, `TaskCard`, `Sidebar`, `Modal` — all are components.

---

### 2. 📦 Props (Properties)

**What is it?**
Props are how you **pass data from a parent component to a child component** — like giving inputs to a function.

In our project:
- `TaskCard` receives `task`, `onEdit`, `onDelete`, `onToggleComplete` as props
- `Modal` receives `isOpen`, `onClose`, `title`, `children` as props

---

### 3. 🔄 useState

**What is it?**
`useState` lets a component **remember things**. When the state changes, React **re-renders** the component automatically.

**Example in our project (Tasks.jsx):**
- `activeTab`: which tab is selected (All, Pending, etc.)
- `searchQuery`: what the user typed in search
- `showModal`: is the form popup open?

---

### 4. 🌍 Context API (Global State)

**What is it?**
Context lets you **share data across the entire app** without passing it manually through every component.

Think of it like a **shared whiteboard** in the middle of a room that every component can read from and write to.

**In our project:** `StudyContext.jsx` holds all subjects, topics, and tasks. Every page can read/update this data using `useStudyContext()`.

---

### 5. 🗺️ React Router DOM (Navigation)

**What is it?**
React Router lets us create **multiple pages** in a single-page React app. It changes the URL (like `/tasks`) and shows the right component without reloading the whole browser.

---

### 6. 📝 forms & Validation

We use **React Hook Form** to handle inputs and **Yup** to set rules (like "Task name cannot be empty"). This makes the forms feel professional and prevents errors.

---

## 📄 Important: The AI Tool & API Key

The **AI Tools** page uses the **Gemini API**. Since this is a local project:
1. You provide your own free key from Google.
2. The key is saved **only in your browser** (localStorage).
3. The app uses it to "talk" to the AI to generate your study materials.

---

## 💡 Key Concepts Summary

| Concept | Used For |
|---|---|
| `useState` | Storing UI state (open modals, active tabs, search text) |
| `useEffect` | Auto-saving to localStorage, scheduling revisions |
| `useContext` | Accessing global subjects/topics/tasks anywhere |
| `useMemo` | Speeding up filtering/sorting of lists |
| React Router | Moving between pages (Dashboard, Subjects, etc.) |
| localStorage | Saving all your study data permanently in your browser |

---

*This project is a complete, real-world example of how to build a clean, functional app with React.*

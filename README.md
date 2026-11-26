# AcadEval – Academic Project Management & Evaluation System

AcadEval is a web application for managing academic projects from start to finish: students register projects and upload submissions, faculty review and grade them, and admins oversee everything from one place.

> **Note:** This is a front-end prototype. It uses mock data (no backend or database), so changes you make in the UI are not saved after a page refresh.

**Repository:** https://github.com/ShobhikSamanta/AcadEval

---

## Features

### Student
- Dashboard with project, submission, grade and team overview
- Register a new project (title, abstract, domain tags, repository URL, team name)
- Build a team by picking students from the directory or adding custom members
- Submit project work, track status, and filter submissions

### Faculty
- Dashboard of mentored projects, pending reviews and completed evaluations
- Review student submissions
- Score work against evaluation criteria and write feedback and summary remarks

### Admin
- Dashboard with institution-wide stats
- View and filter all projects by status
- Manage and browse users (students, faculty, admins)

### General
- Role switcher in the top bar to explore the Student, Faculty and Admin views
- Role-based sidebar navigation
- Responsive, clean UI built with reusable components

---

## Tech Stack

| Area | Technology |
|---|---|
| Framework | [Next.js](https://nextjs.org) 16 (App Router, Turbopack) |
| UI library | React 19 |
| Language | TypeScript |
| Styling | Tailwind CSS 4 |
| Icons | lucide-react |
| Utilities | clsx, tailwind-merge |

---

## Getting Started

### Prerequisites
- [Node.js](https://nodejs.org) 20 or newer
- npm (comes with Node.js)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/ShobhikSamanta/AcadEval.git

# 2. Go into the project folder
cd AcadEval

# 3. Install dependencies
npm install

# 4. Start the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Other scripts

| Command | What it does |
|---|---|
| `npm run dev` | Starts the development server |
| `npm run build` | Creates a production build |
| `npm start` | Runs the production build |
| `npm run lint` | Checks the code with ESLint |

---

## Project Structure

```
acad-eval-system/
├── app/
│   ├── student/        # Dashboard, project registration, submissions
│   ├── faculty/        # Dashboard and submission review
│   ├── admin/          # Dashboard, all projects, users
│   ├── layout.tsx
│   └── page.tsx        # Landing / role-based home
├── components/
│   ├── layout/         # DashboardLayout, Sidebar, Topbar
│   └── ui/             # Button, Card, Input, Table, Badge, Textarea
├── lib/
│   ├── auth-context.tsx  # Demo user + role switching
│   ├── mock-data.ts      # Sample students, faculty, projects, etc.
│   ├── nav.ts            # Role-based navigation items
│   ├── types.ts          # TypeScript types
│   └── utils.ts          # Helper functions
└── public/             # Static assets
```

---

## Demo Users

The app starts as a student. Use the role switcher in the top bar to change views.

| Role | Demo user |
|---|---|
| Student | Shobhik Samanta |
| Faculty | Dr. Sunita Rao |
| Admin | Ravi Shankar |

---

## Future Improvements
- Real authentication and login
- Backend API and database to save data
- Real file uploads for submissions
- Email or in-app notifications
- Exportable reports and grade sheets

---

## Author

**Shobhik Samanta**
GitHub: [@ShobhikSamanta](https://github.com/ShobhikSamanta)
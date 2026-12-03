# CampusFlow 🎓

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express%205-339933?logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-v4-06B6D4?logo=tailwindcss&logoColor=white)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-000000?logo=vercel&logoColor=white)](https://campus-flow-vert.vercel.app/)
[![Backend API](https://img.shields.io/badge/Backend-Render-46E3B7?logo=render&logoColor=white)](https://campusflow-vhdg.onrender.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **An all-in-one campus operations, student life, and placement management platform built with React 19, Node.js, Express, and MongoDB.**

🌐 **Live Application:** [https://campus-flow-vert.vercel.app/](https://campus-flow-vert.vercel.app/)  
⚙️ **Backend API:** [https://campusflow-vhdg.onrender.com](https://campusflow-vhdg.onrender.com)  
*(Note: Backend is hosted on Render free tier — the first request after inactivity may take ~30 seconds to wake up.)*

---

## 📖 About the Project

Universities often rely on disconnected WhatsApp groups, Google Forms, email threads, and spreadsheets to manage everyday campus life alongside placement drives. **CampusFlow** unifies **campus operations, student support, academic readiness, and recruitment workflows** into a single role-based web application.

Beyond managing placement drives and interviews, CampusFlow serves as a daily hub for campus operations — letting students file and track hostel/academic grievances, discover and RSVP to campus events and hackathons, report and recover lost items, practice timed mock assessments, and maintain a verified academic and resume vault.

### 👥 Role-Based Portals
| Role | Capabilities |
|---|---|
| **Student** | Personalized dashboard, academic profile & PDF resume vault, 1-click drive applications, mock OA practice, event RSVPs, grievance ticketing, and lost & found reporting |
| **Campus / TPO Admin** | Full campus oversight, company & drive publishing, candidate verification, interview scheduling, grievance resolution, event & lost-item administration, and 1-click CSV analytics export |
| **Recruiter** | Company & drive management, candidate shortlisting, applicant review, and multi-round interview scheduling |

---

## 🌟 Core Modules & Features

### 🏫 Campus Operations & Student Life

#### 🛡️ 1. Student Grievance Redressal Desk
- **Categorized Support Tickets**: Students file confidential tickets under Hostel, Academics, Infrastructure, or Placement disputes.
- **Transparent Lifecycle**: Real-time status progression (`Open` → `In Progress` → `Resolved`) with administrative resolution notes.

#### 📅 2. Campus Events & Hackathons Hub
- **Centralized Events Registry**: Publish placement orientation talks, technical workshops, hackathons, and guest lectures with venue, date, and time blocks.
- **1-Click RSVP**: Students can bookmark and track upcoming campus activities.

#### 🔍 3. Campus Lost & Found
- **Asset Recovery Board**: Report misplaced items (calculators, ID cards, keys, electronics) with last-seen locations and descriptions.
- **Claim Tracking**: Mark items as recovered once verified and returned at campus security desks.

#### 📄 4. Student Profile & Document Vault
- **Academic Records**: Maintain verified branch, semester CGPA, contact details, and technical skill tags.
- **PDF Resume Vault**: Secure Multer-backed storage for student resumes and portfolios used for instant 1-click applications.
- **Profile Readiness Meter**: Visual checklist tracking profile completeness.

#### 📝 5. Mock Online Assessment (OA) Practice Portal
- **Timed Practice Tests**: Built-in assessment engine covering Data Structures & Algorithms, DBMS & SQL, and Quantitative Aptitude.
- **Instant Scorecards & Explanations**: Real-time grading with accuracy breakdowns and detailed answer solutions.

---

### 💼 Recruitment & Placement Automation

#### 🎯 6. Placement Drives & Automated Cutoff Engine
- **Eligibility Verification**: Automatically validates student CGPA, department, and active backlog limits against company criteria before permitting applications.
- **Drive Q&A Noticeboard**: Dedicated discussion thread on every drive where students ask about syllabus, test patterns, or venues, and admins pin official responses.
- **Multi-Round Tracking**: Track candidates across Online Assessment (OA), Technical Rounds, and Final HR interviews.

#### 🏢 7. Company Directory & Interview Scheduler
- **Partner Management**: Maintain recruiting partner profiles, roles, and package details.
- **Interview Coordination**: Schedule and track upcoming candidate interviews across rounds.

#### 📊 8. Analytics & NAAC/NBA Report Export
- **Interactive KPI Dashboards**: Recharts visualizations tracking cohort placement rates, branch-wise statistics, active recruiters, and scheduled interviews.
- **1-Click CSV Export**: Downloadable `.csv` reports of registered students, branch breakdowns, and placement statuses for institutional reporting.

---

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 19, Vite, Tailwind CSS v4, Framer Motion, React Router v7, Lucide Icons, Recharts, React Hot Toast, Axios |
| **Backend** | Node.js, Express.js (v5), MongoDB, Mongoose ODM, JWT (JSON Web Tokens), Multer (File Uploads), Cookie Parser, Bcrypt.js |
| **Design System** | Custom Warm Pastel System (`#faf6f0`), Plus Jakarta Sans, Inter, JetBrains Mono |
| **Hosting & Cloud** | **Vercel** ([Frontend SPA](https://campus-flow-vert.vercel.app/)), **Render** ([Backend API](https://campusflow-vhdg.onrender.com)), & **MongoDB Atlas** |

---

## 📁 Project Architecture

```text
CampusFlow/
├── client/                     # Frontend Vite + React 19 SPA
│   ├── src/
│   │   ├── api/                # Axios instance & base config
│   │   ├── components/         # Modals, dashboards, and landing components
│   │   │   ├── company/        # Company modals
│   │   │   ├── dashboard/      # Topbar, KPI stat cards, charts
│   │   │   ├── drive/          # Drive modals & DriveQABoard
│   │   │   ├── event/          # Event creation modals
│   │   │   ├── interview/      # Interview scheduling modals
│   │   │   ├── landing/        # Pastel hero, modules overview, features, footer
│   │   │   └── student/        # Student management modals
│   │   ├── context/            # Authentication & dashboard context
│   │   ├── layouts/            # Authenticated AppLayout
│   │   ├── pages/              # Dashboards, Drives, Assessments, Grievances, Events, Lost & Found
│   │   ├── routes/             # Protected role routes & AppRoutes
│   │   └── services/           # API service modules
│   ├── vercel.json             # Vercel SPA routing rewrites
│   └── package.json
│
├── server/                     # Backend Express REST API
│   ├── config/                 # MongoDB connection setup
│   ├── controllers/            # Route business logic
│   ├── middleware/             # JWT authentication, role guards & Multer uploads
│   ├── models/                 # Mongoose schemas (User, StudentProfile, PlacementDrive, Company, Interview, Assessment, Event, Complaint, LostFoundItem, DriveQuestion)
│   ├── routes/                 # API endpoint routers & CSV report exports
│   ├── uploads/                # Storage directory for student PDF resumes
│   ├── server.js               # Express application entry point & healthcheck
│   └── package.json
│
├── LICENSE
└── README.md
```

---

## 🚀 Quickstart

### 1. Clone & Install
```bash
# Clone the repository
git clone https://github.com/Adarshr1927/CampusFlow.git
cd CampusFlow

# Install Server Dependencies
cd server && npm install

# Install Client Dependencies
cd ../client && npm install
```

### 2. Environment Configuration
Copy the example environment files and configure your values:

**`server/.env`** (from `server/.env.example`):
```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/campusflow
JWT_SECRET=campusflow_dev_secret_change_in_production
CLIENT_URL=http://localhost:5173
```

**`client/.env`** (from `client/.env.example`):
```env
VITE_API_URL=http://localhost:5000/api
```

### 3. Run Development Servers
```bash
# Start Backend (from server/):
npm run dev

# Start Frontend (from client/):
npm run dev
```

- **Frontend**: `http://localhost:5173` (Live: `https://campus-flow-vert.vercel.app/`)
- **Backend API**: `http://localhost:5000` (Live: `https://campusflow-vhdg.onrender.com`)

---

## 🔑 Demo Access Credentials

| Role | Email | Password | Scope |
|---|---|---|---|
| **Student** | `student@campus.edu` | `password123` | Drive applications, OA practice, profile vault, events, grievances, lost & found |
| **TPO Admin** | `admin@campus.edu` | `admin123` | Drive publishing, candidate verification, grievance resolution, reports CSV export |
| **Recruiter** | `recruiter@google.com` | `password123` | Candidate shortlisting, interview slot scheduling |

---

## 📜 License
This project is open source and available under the [MIT License](LICENSE).

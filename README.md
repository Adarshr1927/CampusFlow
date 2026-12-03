# CampusFlow 🎓

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express%205-339933?logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-v4-06B6D4?logo=tailwindcss&logoColor=white)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-000000?logo=vercel&logoColor=white)](https://campus-flow-vert.vercel.app/)
[![Backend API](https://img.shields.io/badge/Backend-Render-46E3B7?logo=render&logoColor=white)](https://campusflow-vhdg.onrender.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**CampusFlow** is an integrated campus management and placement platform designed to simplify university operations, student services, and recruitment workflows.

Built using React 19, Node.js, Express 5, and MongoDB, it provides dedicated portals for students, campus administrators, and recruiters.

🌐 **Live Demo:** https://campus-flow-vert.vercel.app/

⚙️ **Backend API:** https://campusflow-vhdg.onrender.com

---

## 📖 About the Project

CampusFlow brings essential campus activities together in one platform, reducing dependency on disconnected communication channels, spreadsheets, and manual administrative processes.

The platform combines student support services, campus event management, academic preparation, and placement automation through a centralized role-based system.

## 👥 User Roles

| Role | Key Responsibilities |
|---|---|
| **Student** | Manage academic profiles, apply for placement drives, practice mock assessments, register for events, submit grievances, and report lost items. |
| **Campus / TPO Admin** | Manage students, companies, placement drives, interviews, grievances, campus events, and institutional reports. |
| **Recruiter** | Manage company profiles, publish recruitment drives, review applicants, shortlist candidates, and schedule interviews. |

---

## 🌟 Core Features

### 🏫 Campus Operations

**1. Student Grievance Management**
- Submit categorized complaints related to hostels, academics, infrastructure, and placements.
- Track complaint progress through Open, In Progress, and Resolved statuses.
- View administrative responses and resolution notes.

**2. Campus Events & Hackathons**
- Discover workshops, hackathons, guest lectures, and placement activities.
- View event schedules, venues, and descriptions.
- RSVP to upcoming campus events.

**3. Lost & Found Management**
- Report misplaced belongings with descriptions and last-seen locations.
- Browse reported items.
- Track item recovery and claim status.

**4. Student Profile & Document Management**
- Maintain academic details, CGPA, department, and technical skills.
- Upload and manage PDF resumes.
- Track profile completeness through a readiness indicator.

**5. Mock Online Assessment Portal**
- Practice questions covering DSA, DBMS, SQL, and Quantitative Aptitude.
- Take timed assessments.
- View scorecards, accuracy breakdowns, and answer explanations.

### 💼 Placement & Recruitment

**6. Placement Drive Management**
- Publish and manage company placement drives.
- Automatically check eligibility using CGPA, department, and backlog criteria.
- Allow eligible students to apply for drives.
- Provide drive-specific Q&A discussions.
- Track candidates across OA, Technical, and HR rounds.

**7. Company Directory & Interview Scheduling**
- Maintain recruiter and company profiles.
- Manage job roles and package information.
- Schedule interviews and track candidate progress across recruitment rounds.

**8. Analytics & Institutional Reporting**
- Interactive dashboards with placement statistics.
- Branch-wise placement performance.
- Recruitment and interview tracking.
- Export student and placement data as CSV reports.

---

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 19, Vite, Tailwind CSS v4 |
| **Routing & UI** | React Router v7, Framer Motion, Lucide Icons |
| **Charts & Notifications** | Recharts, React Hot Toast |
| **API Communication** | Axios |
| **Backend** | Node.js, Express.js 5 |
| **Database** | MongoDB, Mongoose |
| **Authentication** | JWT, Bcrypt.js, Cookie Parser |
| **File Uploads** | Multer |
| **Deployment** | Vercel, Render, MongoDB Atlas |

---

## 📁 Project Structure

```text
CampusFlow/
├── client/
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   │   ├── company/
│   │   │   ├── dashboard/
│   │   │   ├── drive/
│   │   │   ├── event/
│   │   │   ├── interview/
│   │   │   ├── landing/
│   │   │   └── student/
│   │   ├── context/
│   │   ├── layouts/
│   │   ├── pages/
│   │   ├── routes/
│   │   └── services/
│   ├── vercel.json
│   └── package.json
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── uploads/
│   ├── server.js
│   └── package.json
│
├── LICENSE
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js (LTS recommended)
- npm
- MongoDB (local installation or MongoDB Atlas)
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Adarshr1927/CampusFlow.git

cd CampusFlow
```

### 2. Install Dependencies

Install backend dependencies:

```bash
cd server
npm install
```

Install frontend dependencies:

```bash
cd ../client
npm install
```

### 3. Configure Environment Variables

Create a `.env` file inside the `server` directory:

**server/.env**

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/campusflow
JWT_SECRET=replace_with_a_strong_random_secret
CLIENT_URL=http://localhost:5173
```

Create another `.env` file inside the `client` directory:

**client/.env**

```env
VITE_API_URL=http://localhost:5000/api
```

> Never commit environment files or production credentials to GitHub.

### 4. Run the Application

Start the backend:

```bash
cd server
npm run dev
```

Start the frontend in a separate terminal:

```bash
cd client
npm run dev
```

The application will be available at:

| Service | Local URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend | http://localhost:5000 |

---

## ☁️ Deployment

CampusFlow is deployed using the following services:

| Component | Platform |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| Database | MongoDB Atlas |

**Deployment Links:**

- Frontend: https://campus-flow-vert.vercel.app/
- Backend: https://campusflow-vhdg.onrender.com

> **Note:** The backend runs on Render's free tier. Initial requests after inactivity may take approximately 30 seconds while the service starts.

---

## 🔮 Future Improvements

Potential areas for further development include:

- Real-time notifications and communication.
- Advanced placement analytics and reporting.
- Email notifications for important campus activities.
- Enhanced assessment and question management.
- Improved mobile responsiveness.

---

## 📜 License

This project is licensed under the [MIT License](LICENSE).

---

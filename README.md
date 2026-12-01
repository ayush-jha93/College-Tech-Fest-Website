[college_tech_fest_website_readme.md](https://github.com/user-attachments/files/35671101/college_tech_fest_website_readme.md)
# 🚀 College Tech Fest Website

Welcome to the **`College-Tech-Fest-Website`** repository! This is a collaborative team project dedicated to **planning, designing, and building** the official website for our upcoming college technical festival. 

This README serves as our central blueprint to track team activity, organize our file structure, and outline key considerations during development.

---

## 📋 Table of Contents
- [🎯 Project Vision & Planning](#-project-vision--planning)
- [📊 Team Task & Activity Tracker](#-team-task--activity-tracker)
- [📁 Project File Structure](#-project-file-structure)
- [🧠 Important Things to Consider](#-important-things-to-consider)
- [🛠️ Tech Stack](#️-tech-stack)
- [🚀 Local Setup & Git Workflow](#-local-setup--git-workflow)

---

## 🎯 Project Vision & Planning
Our goal is to build a fast, engaging, and easy-to-navigate platform for students, sponsors, and speakers. 

### Development Phases
- **Phase 1: Planning & UI/UX Design** *(Wireframes, color palette, typography, and asset collection)*
- **Phase 2: Core Frontend Development** *(Landing page, event cards, schedule timeline, and responsive layout)*
- **Phase 3: Backend & Integrations** *(Registration forms, database connections, and payment/ticketing links)*
- **Phase 4: Testing & Deployment** *(Mobile responsiveness check, bug fixes, SEO, and live hosting)*

---

## 📊 Team Task & Activity Tracker
All team members must update their task status regularly so everyone stays aligned on project activity.

**Status Legend:** 
🟢 `Completed` | 🟡 `In Progress` | 🔴 `Not Started` | ⏸️ `Blocked / Needs Help`

| Team Member | Role | Current Task / Activity | Branch Name | Status |
| :--- | :--- | :--- | :--- | :--- |
| **[Your Name]** | Project Lead | Repo setup, architecture planning & PR reviews | `main` | 🟡 In Progress |
| **[Member 2]** | UI/UX Designer | Wireframes, hero banner assets & color theme | `design/ui-assets` | 🟢 Completed |
| **[Member 3]** | Frontend Dev | Navigation bar, footer & Landing page | `feature/home-page` | 🟡 In Progress |
| **[Member 4]** | Frontend Dev | Events showcase page & interactive schedule | `feature/events` | 🔴 Not Started |
| **[Member 5]** | Backend / Fullstack | Student registration form & data storage | `feature/registration` | 🔴 Not Started |

> **📌 Daily Activity Rule:** Before starting any new task, check the **GitHub Issues** tab, assign the issue to yourself, and move your status to 🟡 `In Progress`.

---

## 📁 Project File Structure
To keep our codebase clean and prevent file conflicts, place your code in the appropriate folders below:

```text
College-Tech-Fest-Website/
├── assets/                  # Static media files
│   ├── images/              # Event banners, speaker photos, sponsor logos
│   ├── icons/               # Custom SVGs and favicons
│   └── docs/                # Downloadable rulebooks and brochures (PDFs)
├── src/                     # Main source code
│   ├── components/          # Reusable UI blocks (Navbar, Footer, EventCard, Modal)
│   ├── pages/               # Main website views (Home, Events, Schedule, Team, Contact)
│   ├── styles/              # Global CSS, variables, or Tailwind config
│   ├── scripts/             # JavaScript logic, form validation, and animations
│   └── data/                # JSON files storing event details, schedules, and FAQs
├── index.html               # Main entry point of the website
├── .gitignore               # Specifies files/folders Git should ignore (e.g., node_modules)
└── README.md                # Project documentation and team tracker
```

---

## 🧠 Important Things to Consider
As we plan and build this website, every team member must keep these crucial factors in mind:

1. **📱 Mobile-First Responsiveness:** Over 70% of students will open the fest website on their phones via Instagram or WhatsApp links. Test every section on mobile screen sizes first.
2. **⚡ Image & Asset Optimization:** Compress all posters, banners, and speaker photos (use `.webp` format where possible) so the site loads quickly even on slow campus mobile data.
3. **🔒 Form Validation & Data Security:** Ensure registration forms validate student emails, phone numbers, and college IDs properly. Never commit API keys or database secrets to GitHub (use `.env` files).
4. **🎨 Design Consistency:** Stick strictly to the approved font families, button styles, and color palette across all pages so the site looks like one unified product.
5. **♿ Accessibility & Readability:** Ensure high text contrast against dark/neon backgrounds and include `alt` text for all images.
6. **🚦 High-Traffic Readiness:** Registration deadlines bring sudden traffic spikes. Keep scripts lightweight and avoid heavy, unoptimized animations.

---

## 🛠️ Tech Stack
*(Update this list to reflect your team's final choices)*
- **Structure & Styling:** HTML5, CSS3 / Tailwind CSS
- **Interactivity:** JavaScript (ES6+) / React.js
- **Data & Forms:** JSON / Firebase / Google Forms API
- **Version Control & Hosting:** Git, GitHub, Vercel / GitHub Pages

---

## 🚀 Local Setup & Git Workflow

### 1. Clone the Repository
```bash
git clone https://github.com/[your-username]/College-Tech-Fest-Website.git
cd College-Tech-Fest-Website
```

### 2. Follow Safe Branching Rules
**Never push directly to `main`.** Always work on a dedicated branch:
```bash
# 1. Get the latest updates from main
git checkout main
git pull origin main

# 2. Create your feature branch
git checkout -b feature/your-task-name

# 3. Save and push your work
git add .
git commit -m "Add: brief description of your changes"
git push origin feature/your-task-name
```
Once pushed, go to GitHub and open a **Pull Request (PR)** so the Project Lead can review and merge your code.

---

### 💬 Team Communication
- **Project Lead:** [Your Name] (`@yourusername`)
- **Team Group Chat:** [Insert WhatsApp / Discord Link]

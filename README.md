<div align="center">

# 🎓 LearnHub

**Learn something. Build something. Leave something better.**

An open-source e-learning platform built with the MERN stack.

[![Stars](https://img.shields.io/github/stars/udaycodespace/learnhub?style=for-the-badge&logo=github&logoColor=white&color=2563EB)](https://github.com/udaycodespace/learnhub/stargazers)
[![Forks](https://img.shields.io/github/forks/udaycodespace/learnhub?style=for-the-badge&logo=github&logoColor=white&color=7C3AED)](https://github.com/udaycodespace/learnhub/network/members)
[![License](https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge&logo=opensourceinitiative&logoColor=white)](LICENSE)
[![Status](https://img.shields.io/badge/Status-MVP-0EA5E9?style=for-the-badge)](#-roadmap)
[![ECSoC 2026](https://img.shields.io/badge/ECSoC_2026-7C3AED?style=for-the-badge&logo=opensourceinitiative&logoColor=white)](https://summerofcode.xyz/)

![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Express](https://img.shields.io/badge/Express-111827?style=flat-square&logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=20232A)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

---

## 🎯 What is LearnHub?

A full e-learning platform in one codebase: login, courses, enrollment, video lessons, progress tracking, certificates, and admin tools.

It is small enough to read in a weekend and real enough to learn from. Run it, break it, improve it.

<div align="center">

<a href="https://www.summerofcode.xyz/"><img src="assets/ECSoC26.webp" alt="ECSoC '26" width="220"/></a>

**Part of ECSoC '26** · July 1 – August 31, 2026

</div>

---

## ⚙️ How it works

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','lineColor':'#64748B'}}}%%
flowchart TD
    A["🔍 Browse courses"] --> B{"Free or paid?"}
    B -->|Free| D["🎬 Watch lessons"]
    B -->|Paid| C["💳 Mock checkout"]
    C --> D
    D --> E["✅ Mark lessons done"]
    E --> F["🏆 Get certificate"]

    classDef blue fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#1E3A8A
    classDef amber fill:#FEF3C7,stroke:#D97706,stroke-width:2px,color:#78350F
    classDef teal fill:#CCFBF1,stroke:#0F766E,stroke-width:2px,color:#134E4A
    classDef pink fill:#FCE7F3,stroke:#DB2777,stroke-width:2px,color:#831843
    classDef violet fill:#EDE9FE,stroke:#7C3AED,stroke-width:2px,color:#4C1D95
    classDef green fill:#DCFCE7,stroke:#16A34A,stroke-width:2px,color:#14532D
    class A blue
    class B amber
    class C teal
    class D pink
    class E violet
    class F green
```

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','lineColor':'#64748B'}}}%%
flowchart TD
    U["👥 Students · Teachers · Admins"] --> FE["⚛️ React + Material UI"]
    FE -->|REST API| BE["🟢 Express.js + JWT auth"]
    BE --> DB[("🍃 MongoDB")]

    classDef user fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#1E3A8A
    classDef fe fill:#EDE9FE,stroke:#7C3AED,stroke-width:2px,color:#4C1D95
    classDef be fill:#FEF3C7,stroke:#D97706,stroke-width:2px,color:#78350F
    classDef db fill:#CCFBF1,stroke:#0F766E,stroke-width:2px,color:#134E4A
    class U user
    class FE fe
    class BE be
    class DB db
```

---

## ✨ What each role can do

<details>
<summary><b>🎓 Student</b> — learn and earn certificates</summary>

<br/>

- 🔍 Search and filter courses by category, title or rating
- 🎟️ Join free courses instantly, or use mock checkout for paid ones
- 🎬 Watch video lessons, section by section
- ✅ Mark lessons complete and see your progress
- 🏆 Download a PDF certificate when you finish

</details>

<details>
<summary><b>👨‍🏫 Teacher</b> — create and manage courses</summary>

<br/>

- ➕ Create courses with title, description, category and price
- 🎥 Upload `.mp4` lessons into sections
- 📊 See enrollments and student progress
- 🧰 Edit, update or archive your own courses

</details>

<details>
<summary><b>🛡️ Admin</b> — keep the platform healthy</summary>

<br/>

- 👥 View all students and teachers
- 📚 Review and remove courses
- 📊 Track enrollments and completions
- 🔐 Manage roles and permissions

</details>

---

## 🚀 Run it locally

**You need:** Node.js 18+, npm, and MongoDB (or just use Docker below).

<details open>
<summary><b>💻 Option 1: Node.js</b></summary>

<br/>

**1. Clone and install**

```bash
git clone https://github.com/udaycodespace/learnhub.git
cd learnhub
cd backend && npm install
cd ../frontend && npm install
cd ..
```

**2. Set up the environment**

```bash
cp backend/.env.example backend/.env
```

```env
MONGODB_URI=mongodb://localhost:27017/learnhub
PORT=5000
NODE_ENV=development
JWT_SECRET=use-a-long-random-string
FRONTEND_URL=http://localhost:5173
```

**3. Start both servers** (two terminals)

```bash
cd backend && npm start      # http://localhost:5000
```

```bash
cd frontend && npm run dev   # http://localhost:5173
```

**4. Add sample data**

```bash
cd backend && node seed.js
```

</details>

<details>
<summary><b>🐳 Option 2: Docker</b> (no Node or MongoDB needed)</summary>

<br/>

```bash
docker compose up --build
docker compose exec backend node seed.js   # add sample data
docker compose down                        # stop everything
```

Frontend: `http://localhost:5173` · Backend: `http://localhost:5000` · MongoDB: `localhost:27017`

</details>

<details>
<summary><b>🔐 Test accounts</b> (local development only)</summary>

<br/>

Created by `seed.js`. Never use these in production.

| Role | Email | Password |
|:---|:---|:---|
| 🛡️ Admin | `learn@learnhub.com` | `changethispassword` |
| 👨‍🏫 Teacher | `teacher@learnhub.com` | `teacherpassword` |
| 🎓 Student | `student1@learnhub.com` | `student1password` |
| 🎓 Student | `student2@learnhub.com` | `student2password` |

</details>

<details>
<summary><b>🧰 Scripts</b></summary>

<br/>

| Where | Command | What it does |
|:---|:---|:---|
| backend | `npm start` | Start the server |
| backend | `npm run prod` | Run in production mode |
| backend | `node seed.js` | Load sample data |
| frontend | `npm run dev` | Start Vite dev server |
| frontend | `npm run build` | Build for production |
| frontend | `npm run preview` | Preview the build |
| frontend | `npm run lint` | Check code quality |

</details>

<details>
<summary><b>📁 Project structure</b></summary>

<br/>

```
learnhub/
├── backend/      # Express server: config, controllers, middlewares, models, routes, seed.js
├── frontend/     # React app (Vite): components, pages, hooks
├── assets/       # Images
├── docker-compose.yml
├── CONTRIBUTING.md
├── SUPPORT.md
└── LICENSE
```

</details>

---

## 🌱 Contribute

We want contributions that help the next person, not ones that just pad numbers. Fix a bug, add a feature you need, clear up confusing docs, or review a PR.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','lineColor':'#64748B'}}}%%
flowchart TD
    A["💡 Pick an issue or idea"] --> B["💬 Comment and get a go-ahead"]
    B --> C["🔨 Build and test"]
    C --> D["📤 Open a PR"]
    D --> E["✨ Review and merge"]

    classDef blue fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#1E3A8A
    classDef green fill:#DCFCE7,stroke:#16A34A,stroke-width:2px,color:#14532D
    classDef pink fill:#FCE7F3,stroke:#DB2777,stroke-width:2px,color:#831843
    classDef violet fill:#EDE9FE,stroke:#7C3AED,stroke-width:2px,color:#4C1D95
    classDef emerald fill:#D1FAE5,stroke:#059669,stroke-width:2px,color:#065F46
    class A blue
    class B green
    class C pink
    class D violet
    class E emerald
```

<details>
<summary><b>🟢 Good first issues</b></summary>

<br/>

| Type | What you do | Level |
|:---|:---|:---|
| 🐛 Bug fix | Find the cause and fix it | Beginner |
| 🧪 Test | Add a unit test for an edge case | Beginner |
| 📖 Docs | Make a confusing section clear | Easy |
| 🎨 UI polish | Improve spacing, styles, mobile layout | Easy |
| ⚡ Performance | Speed up a slow database call | Intermediate |

</details>

<details>
<summary><b>🙋 New to open source?</b></summary>

<br/>

You don't need permission and you don't need to know everything. You need:

1. **Curiosity:** want to see how things work
2. **Patience:** read code, ask questions
3. **Humility:** review feedback is about the code, not you

Start with a `good-first-issue`, then read [`CONTRIBUTING.md`](CONTRIBUTING.md).

</details>

---

## 🗺️ Roadmap

<details>
<summary><b>✅ Live now</b></summary>

<br/>

Login · Course discovery · Enrollment · Video learning · Progress tracking · Certificates · Teacher dashboard · Admin tools

</details>

<details>
<summary><b>🟡 Planned</b></summary>

<br/>

- 💳 Real payments (Stripe)
- ☁️ Cloud video storage (Cloudinary + CDN)
- 📋 Activity logs and analytics

</details>

<details>
<summary><b>🔵 Open for ideas</b></summary>

<br/>

- 🧪 Automated tests (Jest, Cypress) and CI/CD
- ♿ Accessibility (WCAG, keyboard, screen readers)
- ⚡ Performance (caching, indexing, bundle size)
- 💬 Community features (forums, study groups)

</details>

---

## 👥 Contributors

<div align="center">

<a href="https://github.com/MOHITKOURAV01"><img src="https://github.com/MOHITKOURAV01.png?size=100" width="64" height="64" alt="MOHITKOURAV01" title="MOHITKOURAV01"/></a>
<a href="https://github.com/Jidnyasa-P"><img src="https://github.com/Jidnyasa-P.png?size=100" width="64" height="64" alt="Jidnyasa-P" title="Jidnyasa-P"/></a>
<a href="https://github.com/teja-311"><img src="https://github.com/teja-311.png?size=100" width="64" height="64" alt="teja-311" title="teja-311"/></a>
<a href="https://github.com/Taniya-H"><img src="https://github.com/Taniya-H.png?size=100" width="64" height="64" alt="Taniya-H" title="Taniya-H"/></a>
<a href="https://github.com/Aryanbuha890"><img src="https://github.com/Aryanbuha890.png?size=100" width="64" height="64" alt="Aryanbuha890" title="Aryanbuha890"/></a>
<a href="https://github.com/karan-chaos"><img src="https://github.com/karan-chaos.png?size=100" width="64" height="64" alt="karan-chaos" title="karan-chaos"/></a>
<a href="https://github.com/anshika-guleria"><img src="https://github.com/anshika-guleria.png?size=100" width="64" height="64" alt="anshika-guleria" title="anshika-guleria"/></a>
<a href="https://github.com/sodium16"><img src="https://github.com/sodium16.png?size=100" width="64" height="64" alt="sodium16" title="sodium16"/></a>
<a href="https://github.com/Hunter69240"><img src="https://github.com/Hunter69240.png?size=100" width="64" height="64" alt="Hunter69240" title="Hunter69240"/></a>
<a href="https://github.com/Vachhani-Tapan"><img src="https://github.com/Vachhani-Tapan.png?size=100" width="64" height="64" alt="Vachhani-Tapan" title="Vachhani-Tapan"/></a>

Thank you for showing up and making LearnHub better. 💙

</div>

---

## 🧑‍💼 Project Admin

<div align="center">

<a href="https://github.com/udaycodespace"><img src="https://github.com/udaycodespace.png?size=160" width="100" height="100" alt="udaycodespace"/></a>

### SOMAPURAM UDAY

Maintains LearnHub, supports contributors and reviews ideas.

</div>

**Need help?** 🐛 Bug → [open an issue](https://github.com/udaycodespace/learnhub/issues) · 💡 Idea → start a Discussion · 📖 Contributing → [`CONTRIBUTING.md`](CONTRIBUTING.md) · ❓ Other → [`SUPPORT.md`](SUPPORT.md)

---

## 📄 License

MIT. Use it, change it, share it. Just keep the license and copyright notice. See [`LICENSE`](LICENSE).

<div align="center">

[![Star](https://img.shields.io/badge/Star_on_GitHub-F39C12?style=for-the-badge&logo=github&logoColor=white)](https://github.com/udaycodespace/learnhub)
[![Fork](https://img.shields.io/badge/Fork_the_Project-3498db?style=for-the-badge&logo=github&logoColor=white)](https://github.com/udaycodespace/learnhub/fork)
[![Issue](https://img.shields.io/badge/Open_an_Issue-e74c3c?style=for-the-badge&logo=github&logoColor=white)](https://github.com/udaycodespace/learnhub/issues)

**Learn. Build. Contribute.**

</div>

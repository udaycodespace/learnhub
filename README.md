<div align="center">

# LearnHub 🎓

**Learn something. Build something. Leave something better.** ✨

An open-source e-learning platform built with the MERN stack.

[![Stars](https://img.shields.io/github/stars/udaycodespace/learnhub?style=flat-square&logo=github&color=2563EB)](https://github.com/udaycodespace/learnhub/stargazers)
[![Forks](https://img.shields.io/github/forks/udaycodespace/learnhub?style=flat-square&logo=github&color=7C3AED)](https://github.com/udaycodespace/learnhub/network/members)
[![License: MIT](https://img.shields.io/badge/License-MIT-F59E0B?style=flat-square)](LICENSE)
[![Status: MVP](https://img.shields.io/badge/Status-MVP-0EA5E9?style=flat-square)](#roadmap-)
[![ECSoC 2026](https://img.shields.io/badge/ECSoC-2026-7C3AED?style=flat-square)](https://summerofcode.xyz/)

![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Express](https://img.shields.io/badge/Express-111827?style=flat-square&logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=20232A)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

---

## About 📖

LearnHub is a complete e-learning platform in one codebase: login, courses, enrollment, video lessons, progress tracking, certificates and admin tools.

It is small enough to read in a weekend, and real enough to learn from.

> [!NOTE]
> Payments are mocked and videos are stored locally. Real payments and cloud storage are on the [roadmap](#roadmap-).

---

## Open source programs 🌍

<div align="center">

<a href="https://www.summerofcode.xyz/"><img src="assets/ECSoC26.webp" alt="ECSoC '26" width="200"/></a>

</div>

LearnHub is part of **ECSoC '26** (July 1 to August 31, 2026), an open source competition and mentorship program.

| | Who | When |
|:---|:---|:---|
| **ECSoC contributors** 🏆 | Joined through the program | July 1 to August 31, 2026 |
| **Everyone else** 💙 | Anyone who wants to help | Any time, all year |

> [!TIP]
> You do not have to be in ECSoC to contribute. Issues and pull requests are open outside the program dates too, and you are always welcome here.

---

## How it works ⚙️

### Use cases 🧩

Who can do what on the platform.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','lineColor':'#64748B','clusterBkg':'#F8FAFC','clusterBorder':'#CBD5E1'}}}%%
flowchart TD
    S(["Student 🎓"])
    T(["Teacher 👨‍🏫"])
    A(["Admin 🛡️"])

    subgraph SYS["LearnHub"]
        direction TB
        U1(["Browse and search courses"])
        U2(["Enroll in a course"])
        U3(["Watch lessons"])
        U4(["Track progress"])
        U5(["Download certificate"])
        U6(["Create and edit courses"])
        U7(["Upload videos"])
        U8(["View enrollments"])
        U9(["Manage users and roles"])
        U10(["Remove courses"])
    end

    S --> U1 & U2 & U3 & U4 & U5
    T --> U6 & U7 & U8
    A --> U9 & U10

    classDef student fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#1E3A8A
    classDef teacher fill:#DCFCE7,stroke:#16A34A,stroke-width:2px,color:#14532D
    classDef admin fill:#FCE7F3,stroke:#DB2777,stroke-width:2px,color:#831843
    classDef sUse fill:#EFF6FF,stroke:#2563EB,color:#1E3A8A
    classDef tUse fill:#F0FDF4,stroke:#16A34A,color:#14532D
    classDef aUse fill:#FDF2F8,stroke:#DB2777,color:#831843
    class S student
    class T teacher
    class A admin
    class U1,U2,U3,U4,U5 sUse
    class U6,U7,U8 tUse
    class U9,U10 aUse
```

### Enroll and learn 🎬

What happens between the browser, the API and the database.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','actorBkg':'#DBEAFE','actorBorder':'#2563EB','actorTextColor':'#1E3A8A','signalColor':'#475569','activationBkgColor':'#EDE9FE','activationBorderColor':'#7C3AED','noteBkgColor':'#FEF3C7','noteBorderColor':'#D97706','noteTextColor':'#78350F'}}}%%
sequenceDiagram
    autonumber
    actor S as Student
    participant FE as React App
    participant API as Express API
    participant DB as MongoDB

    S->>FE: Log in
    FE->>API: POST /auth/login
    API->>DB: Check user
    DB-->>API: User found
    API-->>FE: JWT token

    S->>FE: Click Enroll
    FE->>API: POST /enroll (with token)
    activate API
    API->>DB: Save enrollment
    DB-->>API: OK
    deactivate API
    API-->>FE: Enrolled

    S->>FE: Complete a lesson
    FE->>API: Update progress
    API->>DB: Save progress
    Note over S,DB: When all lessons are done, the student can download a PDF certificate 🏆
```

### Architecture 🏗️

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','lineColor':'#64748B'}}}%%
flowchart TD
    U["Browser 🌐"] --> FE["React + Material UI + Vite ⚛️"]
    FE -->|REST API| BE["Express.js with JWT auth 🟢"]
    BE --> DB[("MongoDB 🍃")]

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

## Features ✨

| Role | What they can do |
|:---|:---|
| **Student** 🎓 | Search courses, enroll, watch lessons, track progress, download a PDF certificate |
| **Teacher** 👨‍🏫 | Create courses, upload `.mp4` lessons, see enrollments, edit or archive courses |
| **Admin** 🛡️ | View users, remove courses, track enrollments, manage roles |

---

## Getting started 🚀

**You need:** Node.js 18+, npm, and MongoDB. Or use Docker and skip both.

<details open>
<summary><b>Run with Node.js 💻</b></summary>

<br/>

**1. Clone and install**

```bash
git clone https://github.com/udaycodespace/learnhub.git
cd learnhub
(cd backend && npm install)
(cd frontend && npm install)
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

> [!WARNING]
> Never commit your `.env` file, and use a strong `JWT_SECRET` outside local development.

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
<summary><b>Run with Docker 🐳</b></summary>

<br/>

```bash
docker compose up --build
docker compose exec backend node seed.js   # add sample data
docker compose down                        # stop everything
```

| Service | URL |
|:---|:---|
| Frontend | `http://localhost:5173` |
| Backend | `http://localhost:5000` |
| MongoDB | `localhost:27017` |

</details>

<details>
<summary><b>Test accounts 🔐</b></summary>

<br/>

Created by `seed.js` for local development only.

| Role | Email | Password |
|:---|:---|:---|
| Admin | `learn@learnhub.com` | `changethispassword` |
| Teacher | `teacher@learnhub.com` | `teacherpassword` |
| Student | `student1@learnhub.com` | `student1password` |
| Student | `student2@learnhub.com` | `student2password` |

> [!CAUTION]
> These passwords are public. Delete or change these accounts before any real deployment.

</details>

<details>
<summary><b>Scripts 🧰</b></summary>

<br/>

| Where | Command | What it does |
|:---|:---|:---|
| backend | `npm start` | Start the server |
| backend | `npm run prod` | Run in production mode |
| backend | `node seed.js` | Load sample data |
| frontend | `npm run dev` | Start the Vite dev server |
| frontend | `npm run build` | Build for production |
| frontend | `npm run preview` | Preview the build |
| frontend | `npm run lint` | Check code quality |

</details>

<details>
<summary><b>Project structure 📁</b></summary>

<br/>

```text
learnhub/
├── backend/      Express server: config, controllers, middlewares, models, routes, seed.js
├── frontend/     React app (Vite): components, pages, hooks
├── assets/       Images
├── docker-compose.yml
├── CONTRIBUTING.md
├── SUPPORT.md
└── LICENSE
```

</details>

---

## Contributing 🌱

We want contributions that help the next person: a bug fixed, a feature you needed, docs that were unclear, or a careful review. This is true during ECSoC and after it.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, sans-serif','lineColor':'#64748B'}}}%%
flowchart TD
    A["Pick an issue 💡"] --> B["Comment and get a go-ahead 💬"]
    B --> C["Build and test 🔨"]
    C --> D["Open a pull request 📤"]
    D --> E["Review and merge ✨"]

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
<summary><b>Good first issues 🟢</b></summary>

<br/>

| Type | What you do | Level |
|:---|:---|:---|
| Bug fix 🐛 | Find the cause and fix it | Beginner |
| Test 🧪 | Add a unit test for an edge case | Beginner |
| Docs 📖 | Make a confusing section clear | Easy |
| UI polish 🎨 | Improve spacing, styles, mobile layout | Easy |
| Performance ⚡ | Speed up a slow database call | Intermediate |

</details>

<details>
<summary><b>New to open source? 🙋</b></summary>

<br/>

You do not need permission, and you do not need to know everything. You need curiosity, patience, and the habit of treating review feedback as feedback on code, not on you.

Start with a `good-first-issue`, then read [`CONTRIBUTING.md`](CONTRIBUTING.md).

</details>

---

## Roadmap 🗺️

- [x] Login and roles
- [x] Course search and enrollment
- [x] Video lessons and progress tracking
- [x] PDF certificates
- [x] Teacher dashboard and admin tools
- [ ] Real payments (Stripe) 💳
- [ ] Cloud video storage (Cloudinary and CDN) ☁️
- [ ] Activity logs and analytics 📋
- [ ] Automated tests (Jest, Cypress) and CI/CD 🧪
- [ ] Accessibility (WCAG, keyboard, screen readers) ♿
- [ ] Performance (caching, indexing, bundle size) ⚡
- [ ] Community features (forums, study groups) 💬

Ideas welcome. Open a Discussion.

---

## Contributors 👥

<div align="center">

<a href="https://github.com/MOHITKOURAV01"><img src="https://github.com/MOHITKOURAV01.png?size=100" width="60" height="60" alt="MOHITKOURAV01" title="MOHITKOURAV01"/></a>
<a href="https://github.com/Jidnyasa-P"><img src="https://github.com/Jidnyasa-P.png?size=100" width="60" height="60" alt="Jidnyasa-P" title="Jidnyasa-P"/></a>
<a href="https://github.com/sujalv28"><img src="https://github.com/sujalv28.png?size=100" width="60" height="60" alt="sujalv28" title="sujalv28"/></a>
<a href="https://github.com/teja-311"><img src="https://github.com/teja-311.png?size=100" width="60" height="60" alt="teja-311" title="teja-311"/></a>
<a href="https://github.com/Taniya-H"><img src="https://github.com/Taniya-H.png?size=100" width="60" height="60" alt="Taniya-H" title="Taniya-H"/></a>
<a href="https://github.com/Aryanbuha890"><img src="https://github.com/Aryanbuha890.png?size=100" width="60" height="60" alt="Aryanbuha890" title="Aryanbuha890"/></a>
<a href="https://github.com/karan-chaos"><img src="https://github.com/karan-chaos.png?size=100" width="60" height="60" alt="karan-chaos" title="karan-chaos"/></a>
<a href="https://github.com/anshika-guleria"><img src="https://github.com/anshika-guleria.png?size=100" width="60" height="60" alt="anshika-guleria" title="anshika-guleria"/></a>
<a href="https://github.com/sodium16"><img src="https://github.com/sodium16.png?size=100" width="60" height="60" alt="sodium16" title="sodium16"/></a>
<a href="https://github.com/Hunter69240"><img src="https://github.com/Hunter69240.png?size=100" width="60" height="60" alt="Hunter69240" title="Hunter69240"/></a>
<a href="https://github.com/Vachhani-Tapan"><img src="https://github.com/Vachhani-Tapan.png?size=100" width="60" height="60" alt="Vachhani-Tapan" title="Vachhani-Tapan"/></a>

Thank you for making LearnHub better. 💙

</div>

---

## Project Admin 🧑‍💼

<div align="center">

<a href="https://github.com/udaycodespace"><img src="https://github.com/udaycodespace.png?size=160" width="100" height="100" alt="udaycodespace"/></a>

**SOMAPURAM UDAY**

Maintains LearnHub, supports contributors and reviews ideas.

</div>

**Need help?** Found a bug: [open an issue](https://github.com/udaycodespace/learnhub/issues). Have an idea: start a Discussion. Other questions: see [`SUPPORT.md`](SUPPORT.md).

---

## License 📄

MIT. Use it, change it, share it, and keep the license and copyright notice. See [`LICENSE`](LICENSE).

<div align="center">

[![Star](https://img.shields.io/badge/Star_on_GitHub-F39C12?style=for-the-badge&logo=github&logoColor=white)](https://github.com/udaycodespace/learnhub)
[![Fork](https://img.shields.io/badge/Fork_the_Project-3498db?style=for-the-badge&logo=github&logoColor=white)](https://github.com/udaycodespace/learnhub/fork)
[![Issue](https://img.shields.io/badge/Open_an_Issue-e74c3c?style=for-the-badge&logo=github&logoColor=white)](https://github.com/udaycodespace/learnhub/issues)

</div>

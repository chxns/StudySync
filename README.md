<div align="center">

<img src="https://via.placeholder.com/900x200/C8853A/FFFFFF?text=StudySync" alt="StudySync Banner" width="100%" />

# 📅 StudySync

**An AI-powered study calendar that transforms your exam dates and modules into a personalised, always-up-to-date revision plan — built around your schedule.**

🌐 [Visit studysync.app](https://studysync.app) &nbsp;·&nbsp; 📬 [Join the Waitlist](https://studysync.app/#signup) &nbsp;·&nbsp; 🐛 [Report a Bug](https://github.com/chxns/studysync/issues/new?template=bug_report.md) &nbsp;·&nbsp; 💡 [Request a Feature](https://github.com/chxns/studysync/issues/new?template=feature_request.md)

---

[![MIT License](https://img.shields.io/badge/License-MIT-amber.svg?style=flat-square)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](https://github.com/chxns/studysync/blob/main/CONTRIBUTING.md)
[![GitHub Discussions](https://img.shields.io/badge/Community-Discussions-blue?style=flat-square&logo=github)](https://github.com/chxns/studysync/discussions)
[![Follow on X](https://img.shields.io/badge/Follow-%40StudySyncApp-000000?style=flat-square&logo=x)](https://x.com/StudySyncApp)
[![Instagram](https://img.shields.io/badge/Instagram-%40StudySyncApp-E4405F?style=flat-square&logo=instagram&logoColor=white)](https://instagram.com/StudySyncApp)

</div>

---

> **StudySync** is a web-based study planning tool for students. Enter your modules and exam dates, and the AI engine builds a weighted, prioritised revision calendar in seconds. When plans change, your calendar updates automatically — no manual rescheduling needed.

---

## 📸 Screenshots

<!-- Replace with real screenshots once available -->

| Dashboard | Calendar View | Module Setup |
|-----------|--------------|--------------|
| ![Dashboard](https://via.placeholder.com/380x240/FBF5EC/C8853A?text=Dashboard) | ![Calendar](https://via.placeholder.com/380x240/F2E8D5/8B4513?text=Calendar+View) | ![Modules](https://via.placeholder.com/380x240/FBF5EC/C8853A?text=Module+Setup) |

---

## ✨ Features

- **AI-Generated Study Calendar** — Input your modules, exam dates, and daily availability. StudySync's AI engine generates a complete, balanced revision timetable weighted by subject difficulty and proximity to each exam.
- **Live Rescheduling** — Changed exam date? New commitment? Update one field and your entire calendar reconfigures instantly — no manual effort required.
- **Smart Prioritisation** — As you tick off completed sessions, StudySync redistributes remaining time to keep your highest-risk subjects front and centre.
- **Progress Tracking** — Mark topics and sessions as done and watch your study completion percentage grow in real time.
- **Customisable Intensity** — Tell StudySync how many hours per day you can commit and which days are off-limits. It adapts to you, not the other way around.
- **Multi-Module Support** — Handle an unlimited number of subjects and exams in a single calendar, all colour-coded and easy to navigate.
- **Exam Countdown Indicators** — At-a-glance urgency markers so you always know which exam is coming up soonest.
- **Privacy First** — No selling of your data, no intrusive analytics. Your study information stays yours.
- **Free to Get Started** — Core features are free. No credit card required to join the waitlist or use the app at launch.

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/) v18 or higher
- [npm](https://www.npmjs.com/) v9 or higher (comes with Node.js)
- [Git](https://git-scm.com/)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/chxns/studysync.git

# 2. Move into the project directory
cd studysync

# 3. Install dependencies
npm install

# 4. Copy the environment variables template
cp .env.example .env.local
```

Open `.env.local` and fill in your environment variables (API keys, database URL, etc.). See [Configuration](#️-configuration) below for details.

### Running the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser. The page hot-reloads as you edit files.

### Building for Production

```bash
npm run build
npm start
```

---

## ⚙️ Configuration

StudySync uses environment variables for configuration. Copy `.env.example` to `.env.local` and set the following:

| Variable | Description | Required |
|---|---|---|
| `NEXT_PUBLIC_APP_URL` | The public URL of your deployment | ✅ |
| `OPENAI_API_KEY` | Your OpenAI API key for the AI scheduling engine | ✅ |
| `DATABASE_URL` | PostgreSQL connection string | ✅ |
| `NEXTAUTH_SECRET` | Secret key for session management | ✅ |
| `NEXTAUTH_URL` | Base URL for authentication callbacks | ✅ |
| `SMTP_HOST` | SMTP host for email notifications | Optional |
| `SMTP_PORT` | SMTP port | Optional |
| `SMTP_USER` | SMTP username | Optional |
| `SMTP_PASS` | SMTP password | Optional |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | Next.js 14, React 18, TypeScript |
| **Styling** | Tailwind CSS |
| **AI Engine** | OpenAI API (GPT-4o) |
| **Database** | PostgreSQL via Prisma ORM |
| **Auth** | NextAuth.js |
| **Testing** | Jest, React Testing Library, Playwright (E2E) |
| **CI/CD** | GitHub Actions |
| **Deployment** | Vercel |

---

## 🗂️ Project Structure

```
studysync/
├── src/
│   ├── app/                  # Next.js App Router pages & layouts
│   ├── components/           # Reusable UI components
│   │   ├── calendar/         # Calendar views and day cells
│   │   ├── modules/          # Module input and management
│   │   └── ui/               # Shared UI primitives (buttons, cards, etc.)
│   ├── lib/                  # Utility functions and helpers
│   ├── hooks/                # Custom React hooks
│   ├── server/               # Server actions and API route handlers
│   │   └── ai/               # AI scheduling engine logic
│   └── types/                # TypeScript type definitions
├── prisma/
│   └── schema.prisma         # Database schema
├── public/                   # Static assets
├── tests/
│   ├── unit/                 # Unit tests
│   └── e2e/                  # End-to-end Playwright tests
├── .env.example              # Environment variable template
├── CONTRIBUTING.md
└── README.md
```

---

## 🧪 Running Tests

```bash
# Run all unit tests
npm test

# Run tests in watch mode
npm run test:watch

# Run end-to-end tests
npm run test:e2e

# Check test coverage
npm run test:coverage
```

---

## 🐳 Running with Docker

```bash
# Build and start all services
docker compose up --build

# Run in detached mode
docker compose up -d

# Stop all services
docker compose down
```

The app will be available at [http://localhost:3000](http://localhost:3000).

---

## 📖 Documentation

Full documentation lives in the [StudySync Wiki](https://github.com/chxns/studysync/wiki).

**Getting Started:**
[First Steps](https://github.com/chxns/studysync/wiki/First-Steps) · [Adding Your Modules](https://github.com/chxns/studysync/wiki/Adding-Modules) · [Understanding Your Calendar](https://github.com/chxns/studysync/wiki/Understanding-Your-Calendar)

**How It Works:**
[AI Scheduling Engine](https://github.com/chxns/studysync/wiki/AI-Scheduling-Engine) · [Rescheduling Logic](https://github.com/chxns/studysync/wiki/Rescheduling-Logic) · [Priority Weighting](https://github.com/chxns/studysync/wiki/Priority-Weighting)

**Development:**
[Run Dev Server](https://github.com/chxns/studysync/wiki/Run-Dev-Server) · [Environment Variables](https://github.com/chxns/studysync/wiki/Environment-Variables) · [Database Setup](https://github.com/chxns/studysync/wiki/Database-Setup)

**Need help?** [Visit the Discussions page →](https://github.com/chxns/studysync/discussions)

---

## 🤝 Contributing

Contributions are what make open source so powerful — thank you for considering helping out!

Please read [CONTRIBUTING.md](https://github.com/chxns/studysync/blob/main/CONTRIBUTING.md) before you start. Here are the key ways to get involved:

1. **⭐ Star the repo** — It helps more students discover StudySync and signals that the project is worth maintaining.
2. **🐛 Report bugs** — Found something broken? [Open an issue](https://github.com/chxns/studysync/issues/new?template=bug_report.md) with as much detail as possible.
3. **💡 Suggest features** — Got an idea? [Start a discussion](https://github.com/chxns/studysync/discussions) or [open a feature request](https://github.com/chxns/studysync/issues/new?template=feature_request.md).
4. **🔧 Submit a pull request** — Check the [open issues](https://github.com/chxns/studysync/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) labelled `good first issue` for a great starting point.
5. **📣 Spread the word** — Share StudySync with a student who needs it. Post on Instagram, LinkedIn, Reddit — every mention helps.
6. **🌍 Translations** — Want to help localise StudySync? See [Contributing Translations](https://github.com/chxns/studysync/wiki/Contributing-Translations).
7. **💬 Answer questions** — Know the answer to someone's question in [Discussions](https://github.com/chxns/studysync/discussions)? Jump in!

### Commit Message Format

We follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```
feat: add Google Calendar sync
fix: resolve timezone offset on exam dates
docs: update environment variable table
chore: upgrade Next.js to 14.3
```

Please include the related issue number in your commit where applicable (e.g. `feat: add dark mode support #42`).

---

## 🗺️ Roadmap

Here's what we're working towards:

- [ ] **Google Calendar sync** — Import existing events so StudySync can work around them
- [ ] **Mobile app** (iOS & Android) — Native apps built with React Native
- [ ] **Offline support** — Service worker + local-first data storage
- [ ] **Pomodoro timer integration** — Built-in focus timer linked to study sessions
- [ ] **Collaborative planning** — Share calendars with study groups
- [ ] **Browser extension** — Quick-add exam dates from university portals
- [ ] **iCal export** — Push your StudySync calendar to any calendar app

Track progress and vote on features in [Discussions → Roadmap](https://github.com/chxns/studysync/discussions/categories/roadmap).

---

## 💬 Community

- 💬 [GitHub Discussions](https://github.com/chxns/studysync/discussions) — Ask questions, share tips, and talk to the team
- 📸 [Instagram @StudySyncApp](https://instagram.com/StudySyncApp) — Screenshots, updates, and student features
- 𝕏 [X @StudySyncApp](https://x.com/StudySyncApp) — Announcements and quick updates
- 👥 [Facebook](https://facebook.com/StudySyncApp) — Community group for users and early adopters

---

## 🔒 Privacy & Security

StudySync is built with student privacy in mind:

- We do **not** sell or share your data with third parties
- All calendar data is encrypted at rest
- You can **export or delete** your account and data at any time
- Found a security vulnerability? Please report it responsibly via [SECURITY.md](https://github.com/chxns/studysync/blob/main/SECURITY.md) rather than opening a public issue

---

## 📄 License

Distributed under the [MIT License](https://github.com/chxns/studysync/blob/main/LICENSE).

You are free to use, modify, and distribute this software. If you build something with StudySync, we'd love to hear about it — [open a Discussion](https://github.com/chxns/studysync/discussions) and share it!

---

## 🙏 Acknowledgements

- [OpenAI](https://openai.com) — AI scheduling engine
- [Vercel](https://vercel.com) — Hosting and deployment
- [Prisma](https://prisma.io) — Database ORM
- [Next.js](https://nextjs.org) — React framework
- [Shields.io](https://shields.io) — Readme badges
- All the students who gave feedback during early testing ☕

---

<div align="center">

Made with ☕ for students, by students.

**[studysync.app](https://studysync.app)** &nbsp;·&nbsp; [Instagram](https://instagram.com/StudySyncApp) &nbsp;·&nbsp; [X](https://x.com/StudySyncApp) &nbsp;·&nbsp; [Facebook](https://facebook.com/StudySyncApp)

</div>

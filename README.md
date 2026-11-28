# 🌷 Nourin NEET

### A little study space for big dreams.

**Nourin NEET** is a personalized NEET preparation and study-tracking web application built with React. Designed to make everyday preparation more organized, it brings syllabus tracking, daily study tasks, timetable planning, and mock test performance into one simple workspace.

The idea is simple: make consistent progress, one chapter at a time.

---

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=white" />
  <img src="https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/Database-Dexie.js-orange?style=for-the-badge" />
</p>

## ✨ Features

### 📊 Personal Dashboard
- Overview of daily study tasks.
- Completion progress indicators.
- Subject-wise learning progress.
- Quick access to the study timetable.
- Motivational reminders to stay consistent.

### 📚 Syllabus Tracker
- Preloaded syllabus topics across Physics, Chemistry, and Biology.
- Add custom chapters and topics.
- Track each chapter through four stages:
  - Not started
  - Learning
  - Practising
  - Revised
- Subject-wise revision progress.
- Edit and delete individual chapters.

### 🗓️ Study Timetable
- Create personalized study sessions.
- Select subjects, topics, dates, and time slots.
- View sessions organized by date.
- Mark completed sessions.
- Track daily timetable completion.
- Edit your schedule by deleting and recreating sessions.

### 📝 Mock Test Tracker
- Record NEET mock test results.
- Enter individual subject scores:
  - Physics: 180 marks
  - Chemistry: 180 marks
  - Biology: 360 marks
- Automatically calculate total scores out of 720.
- View score percentages.
- Track your latest score and personal best.
- Maintain a history of previous mock tests.

### 💾 Local Data Storage
- Powered by IndexedDB through Dexie.js.
- Automatically saves tasks, chapters, timetable sessions, and test results.
- Your data stays in the browser on your device.
- No account registration or backend server required.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React 19 | User interface |
| Vite 8 | Development and build tooling |
| JavaScript | Application logic |
| CSS3 | Responsive styling |
| Dexie.js | IndexedDB database management |
| IndexedDB | Local persistent storage |

## 📖 Syllabus Coverage

The application comes with 50 preloaded syllabus topics.

| Subject | Topics |
|---|---:|
| ⚡ Physics | 20 |
| 🧪 Chemistry | 20 |
| 🌿 Biology | 10 |
| **Total** | **50** |

The syllabus data is maintained separately, making it easier to update as needed. Always verify coverage against the official syllabus for your examination year.

---

## 🚀 Getting Started

### Prerequisites

- Node.js
- npm
- A modern web browser

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/atkswalih/nourin-neet.git
```

**2. Navigate into the project**

```bash
cd nourin-neet
```

**3. Install dependencies**

```bash
npm install
```

**4. Start the development server**

```bash
npm run dev
```

**5. Open the application**

Visit:

```text
http://localhost:5173
```

### Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start development server |
| `npm run build` | Build production application |
| `npm run preview` | Preview production build |
| `npm run lint` | Run ESLint checks |

---

## 📂 Project Structure

```text
nourin-neet/
│
├── public/
│
├── src/
│   ├── App.jsx
│   ├── App.css
│   ├── db.js
│   ├── syllabus.js
│   ├── index.css
│   └── main.jsx
│
├── index.html
├── package.json
├── package-lock.json
├── eslint.config.js
└── vite.config.js
```

## 🔐 Data & Privacy

Nourin NEET uses browser-based IndexedDB storage through Dexie.js.

- Study information is stored locally in the browser.
- No remote database or account system is configured.
- Clearing browser site data can permanently erase saved progress.
- Data does not automatically synchronize between devices or browsers.

**Tip:** Keep your browser data safe if you want to preserve your study history.

## 💡 Why I Built This

This project was built around a simple idea: preparing for a competitive examination is already challenging enough. Keeping track of chapters, daily targets, revision, and mock test performance shouldn't add to that pressure.

Nourin NEET brings these everyday study activities together in one personalized space.

## 🔮 Future Improvements

- Visual performance analytics and score charts.
- Study streaks and consistency tracking.
- Export and import study progress.
- Cloud backup and synchronization.
- Revision reminders and notifications.
- More detailed subject-wise performance insights.

## 👨‍💻 Developer

**Mohamed Swalih**

Full Stack Python Developer | Software Developer

- GitHub: [@atkswalih](https://github.com/atkswalih)

---

<p align="center">
  <strong>Little steps. Big dreams. 🌷</strong>
  <br/>
  Made with ❤️ for Nourin.
</p>

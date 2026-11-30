# 🗂️ TaskBoard

A Kanban-style task management app – register, create project boards and move tasks across customizable columns. Inspired by Trello and Notion.

> The app lives in the [`taskboard/`](./taskboard) folder.

## 🔧 Tech stack

- **Frontend:** React 18, TypeScript, React Router
- **Styling:** Tailwind CSS, Material UI (MUI)
- **Backend:** Firebase (Auth, Firestore)
- **i18n:** i18next / react-i18next
- **Testing:** Playwright
- **Code quality:** ESLint (incl. jsx-a11y), Prettier
- **Deployment:** GitHub Pages

## ✨ Features

- 🔐 **Authentication** – sign up, log in and log out with Firebase Auth
- 🧠 **Project boards** – create multiple boards
- 🗃️ **Kanban view** – To Do, In Progress and Done columns
- 📝 **Task management** – add, edit and delete tasks
- 🎛️ **Custom columns** – rename or add columns dynamically
- 🌍 **Internationalization** – translations with i18next

## 🚀 Getting started

```bash
git clone https://github.com/DusAN523/TaskBoard---portfolio-project.git
cd TaskBoard---portfolio-project/taskboard
npm install
```

Create `taskboard/.env` with your Firebase project config:

```bash
REACT_APP_FIREBASE_API_KEY=...
REACT_APP_FIREBASE_AUTH_DOMAIN=...
REACT_APP_FIREBASE_PROJECT_ID=...
REACT_APP_STORAGE_BUCKET=...
REACT_APP_MESSAGING_SENDER_ID=...
REACT_APP_FIREBASE_APP_ID=...
REACT_APP_MEASUREMENT_ID=...
```

Then run `npm start` – the app opens at `http://localhost:3000`.

### Useful scripts

| Command | What it does |
| --- | --- |
| `npm start` | Start the dev server |
| `npm run build` | Production build |
| `npm run lint` | Run ESLint |
| `npx playwright test` | Run Playwright tests |
| `npm run deploy` | Build and deploy to GitHub Pages |

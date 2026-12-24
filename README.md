# BugWar

A web app for running a team-based debugging competition. Teams of two register, solve three timed rounds of code questions, and organisers manage everything from an admin dashboard.

## Features

**Participants**
- Team registration with automatic team IDs (`TEAM001`, `TEAM002`, …)
- Three rounds, each with up to 10 random questions and a 15-minute timer
- Typed answers, graded on the server (ignores letter case and extra spacing around operators)
- Score and pass/fail result (pass mark 70%)
- Browser-side deterrents: full screen, blocked copy/paste, and auto-submit on tab switch

**Organisers**
- Password-protected admin login (8-hour session)
- Dashboard statistics
- Add, edit and delete questions
- View and delete teams
- View results and the leaderboard (ranked by total score)

## Tech stack

- **Frontend:** HTML, CSS, vanilla JavaScript
- **Backend:** Node.js, Express 5
- **Database:** MongoDB with Mongoose
- **Auth:** bcrypt and JSON Web Tokens

## Project structure

```
BugWar/
├── client/              # Static pages served by Express
│   ├── assets/          # Logo and hero image
│   ├── css/
│   ├── js/
│   └── *.html
├── server/
│   ├── config/db.js     # MongoDB connection
│   ├── controllers/
│   ├── middleware/      # Admin token check
│   ├── models/          # Team, Question, Result, SecurityLog
│   ├── routes/
│   └── server.js        # Entry point
├── .env                 # Secrets (do not commit)
└── package.json
```

## Getting started

### Requirements
- Node.js 18 or later
- A MongoDB server (local or Atlas)

### Install

```bash
cd BugWar
npm install
```

### Configure

Create a `.env` file in the project root:

```env
PORT=3000
MONGO_URI=mongodb://127.0.0.1:27017/bugwar
JWT_SECRET=replace-with-a-long-random-string
ADMIN_USERNAME=admin
ADMIN_PASSWORD_HASH=replace-with-a-bcrypt-hash
```

Generate the password hash:

```bash
node -e "require('bcrypt').hash('YourPassword', 10).then(console.log)"
```

### Run

```bash
npm start        # production
npm run dev      # auto-restart with nodemon
```

Open `http://localhost:3000`. The admin login is at `/admin-login.html`.

> **Linux hosting:** file names are case-sensitive there, and some imports don't match. See known issue 1 before deploying.

## Using the app

1. Log in as admin and add questions for rounds 1, 2 and 3. Each needs a round, language, type (`bug` or `output`), question text and answer. Code and explanation are optional.
2. Teams register, accept the rules and start Round 1.
3. After each round, answers are submitted and scored. A team can submit each round only once.
4. Track results and rankings in the admin dashboard.

## API

"Admin" routes need the header `Authorization: Bearer <token>`.

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| POST | `/api/auth/login` | Public | Admin login |
| POST | `/api/teams/register` | Public | Register a team |
| PUT | `/api/teams/start/:teamId` | Public | Record start time |
| PUT | `/api/teams/finish/:teamId` | Public | Record finish time |
| GET, PUT, DELETE | `/api/teams/:teamId` | Admin | Manage a team |
| GET | `/api/teams` | Admin | List teams |
| GET | `/api/questions/round/:round` | Public | Random questions for a round |
| GET | `/api/questions` | Admin | List all questions |
| POST | `/api/questions/add` | Admin | Add a question |
| GET, PUT, DELETE | `/api/questions/:id` | Admin | Manage a question |
| POST | `/api/results/save` | Public | Submit and score answers |
| GET | `/api/results` | Admin | List results |
| GET | `/api/admin/dashboard` | Admin | Statistics |
| GET | `/api/admin/teams` | Admin | List teams |
| GET, DELETE | `/api/admin/team/:teamId` | Admin | View or delete a team |
| GET | `/api/admin/leaderboard` | Admin | Leaderboard |

## Known issues

Fix these before running a real competition.

1. **Fails to start on Linux.** The code imports `questionController`, `resultController` and `Team`, but the files are `questioncontroller.js`, `resultcontroller.js` and `team.js`.
2. **Answers are exposed.** `/api/questions/round/:round` sends each question's `answer` and `explanation` to the browser.
3. **Database credentials are logged.** `server.js` prints `MONGO_URI` at startup.
4. **Results can be faked.** Result submission is unauthenticated, trusts the team name and question list sent by the browser, and so allows a one-question "perfect" score.
5. **Round 2 doesn't enforce the pass mark.** It goes straight to Round 3, and the server doesn't check eligibility for any round.
6. **Completion times aren't recorded.** The client never calls the start or finish endpoints, so leaderboard time stays at zero.
7. **Public leaderboard page doesn't load.** `leaderboard.html` calls an admin-only endpoint without a token.
8. **Unsafe input handling.** Team names go unescaped into a database regex and into admin page HTML.
9. **Timers and anti-cheat run only in the browser**, so they can be bypassed.

## Security note

Never commit or share `.env`. Add it to `.gitignore`, and if this project has already been shared with the file included, change the database password, JWT secret and admin password.

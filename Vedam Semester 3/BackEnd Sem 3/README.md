# BackEnd Sem 3

Node.js + Express backend course, building from a bare HTTP server up to a full auth system (JWT, password reset by email, OTP via Twilio) backed by MongoDB.

## Lecture guide

| Folder | Topic | Key concepts / packages |
|---|---|---|
| Lecture 1 | Node intro | Running a first `index.js`, `package.json` |
| Lecture 2 | First Express server | `express`, `http`, `os`; `GET` / `POST` routes |
| Lecture 3 | Routing | Query strings (`/search`), route params (`/new/:id`) |
| Lecture 4 | Products API + frontend | CRUD-style `/product`, `/product/:id`, `/search`; `cors`; `App.jsx` that consumes the API |
| Lecture 5 | Sign Up / Login with MongoDB | `mongoose` (in `db.js`), password hashing with `bcrypt`, React `frontend/` with `SignUp` and `Login` pages |
| Lecture 6 | Mongo/Mongoose refinement | `app.js` + `db.js` |
| Lecture 7 | JWT auth | `jsonwebtoken`, `bcryptjs`; protected `/admin` and `/api` routes; frontend |
| Lecture 8 | Database connection practice | `db.js`, `index.js` |
| Lecture 9 | Forgot / reset password | `nodemailer`, `crypto` reset tokens; `/forgetPassword`, `/resetPassword`, `/testEmail`; frontend adds `ForgotPassword` and `ResetPassword` pages |
| Lecture 10 | Auth + error handling | Same flow as 9 in one `app.js`, plus an `/error` route |
| Lecture 10 P2 | Restructured project | Split into `Models/` (User), `Routers/` (SignUp, Login, Password, Admin, Auth, index) and `Utils/` (sendEmail) |
| Lecture 11 | Twilio OTP | Everything from 10 P2 plus `Routers/OTP.js` and `TwilioService.js` for SMS OTP verification |

## Progression

1. **L1–4:** Express basics, routes, params, CORS, talking to a React frontend.
2. **L5–8:** MongoDB persistence, hashing, login with JWT.
3. **L9–10:** Email-based password reset.
4. **L10 P2–11:** Modular architecture (models/routers/utils) and OTP verification.

## Running a lecture

```bash
cd "Lecture N"
npm install            # from the BackEnd Sem 3 root if the lecture has no package.json
node app.js            # or: node index.js
# lectures with a frontend/:
cd frontend && npm install && npm run dev
```

Lectures that use MongoDB, email or Twilio need their own credentials (Mongo URI, SMTP login, Twilio SID/token) in a `.env` or in the code. Lecture 11 has a `.gitignore` for this; never commit real secrets.

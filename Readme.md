# AuthApp: MERN Authentication

Sign-up, login and role-based access for students and teachers, built with React, Express and MongoDB.

**Live demo:** https://auth-app-mern-green.vercel.app

![Sign-up page](docs/signup.png)

## Features

- Sign-up and login, with passwords hashed using bcrypt
- JWT stored in an HTTP-only cookie, valid for 2 hours
- Separate pages and API routes for students and teachers
- Route guards on both the React side and the Express side
- CORS limited to the allowed frontend URLs

## How login works

```mermaid
sequenceDiagram
  participant B as Browser
  participant A as Express API
  participant D as MongoDB
  B->>A: POST /api/users/login
  A->>D: Find user by email
  A->>A: Compare password with bcrypt
  A-->>B: JWT in an HTTP-only cookie
  B->>A: GET /api/users/student (cookie sent automatically)
  A->>A: Verify JWT, then check role
  A-->>B: Protected data
```

## API

| Method | Route | Access |
| --- | --- | --- |
| POST | `/api/users/signup` | Public |
| POST | `/api/users/login` | Public |
| GET | `/api/users/test` | Logged in |
| GET | `/api/users/student` | Student |
| GET | `/api/users/teacher` | Teacher |

## Run it

You need Node.js and a MongoDB database.

```bash
git clone https://github.com/Yaqoob-Samoon/auth-app-mern.git
cd auth-app-mern

# API: http://localhost:3000
cd backend
cp .env.example .env      # then fill in your values
npm install
npm start
```

```bash
# Frontend: http://localhost:5173
cd frontend
cp .env.example .env
npm install
npm run dev
```

When deploying, set `CLIENT_URL` to the frontend URL and `NODE_ENV=production` on the API so cookies work across sites.

## Next steps

- [ ] Refresh tokens, so users stay logged in safely
- [ ] A logout route that clears the cookie
- [ ] A `/me` route that returns the current user after a page refresh

## Author

**Yaqoob Samoon** · [GitHub](https://github.com/Yaqoob-Samoon) · [LinkedIn](https://www.linkedin.com/in/yaqoob-samoon-2a981a265/)

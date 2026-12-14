# Next.js Authentication

Email and password authentication built with **Next.js 16, React 19 and TypeScript**. Users can sign up, log in and access a protected page of training activities, with sessions stored in SQLite.

I built this project to learn how authentication and session management work in the App Router.

## Features

- Sign up and log in with email and password
- Signup validation (email format, minimum 8-character password) with clear error messages
- Database-backed sessions managed with Lucia
- Protected page available only to signed-in users
- Logout that invalidates the session

## Security Highlights

- Passwords are hashed with **scrypt** using a unique random salt
- Password hashes are compared with `timingSafeEqual`
- Session cookies are HTTP-only, and marked `Secure` in production
- Parameterised SQL queries protect against SQL injection
- Authentication logic runs on the server through Server Actions

## Tech Stack

| Area             | Technology              |
| ---------------- | ----------------------- |
| Framework        | Next.js 16 (App Router) |
| UI               | React 19                |
| Language         | TypeScript              |
| Authentication   | Lucia 3                 |
| Database         | SQLite (better-sqlite3) |
| Password hashing | Node.js `crypto`        |

## How It Works

1. The form on `/` runs in login or signup mode, set by `?mode=login` or `?mode=signup`.
2. A Server Action creates the new user or checks the existing user's password.
3. On success, a session is created, a cookie is set and the user is sent to `/training`.
4. `/training` verifies the session on the server, redirecting to `/` if it is invalid.
5. Logging out invalidates the session and clears the cookie.

## Next.js Concepts Demonstrated

| Concept                         | Where                       |
| ------------------------------- | --------------------------- |
| Server Actions                  | `actions/auth-actions.ts`   |
| Client form with `useActionState` | `components/auth-form.tsx` |
| Route groups and nested layouts | `app/(auth)/`               |
| URL search parameters           | `app/page.tsx`              |
| Cookies API                     | `lib/auth.ts`               |
| Protected Server Component      | `app/(auth)/training/`      |

## Getting Started

**Prerequisites:** Node.js 20.9+ and npm. No environment variables are needed.

```bash
git clone https://github.com/princekakkar34/nextjs-authentication.git
cd nextjs-authentication
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The database and sample training activities are created automatically on first run.

For a production build, run `npm run build` followed by `npm start`.

## Project Structure

```
app/
  page.tsx                # login and signup page
  layout.js               # root layout
  (auth)/
    layout.tsx            # header with logout
    training/page.tsx     # protected page
components/auth-form.tsx  # login and signup form
actions/auth-actions.ts   # signup, login and logout
lib/
  auth.ts                 # session management
  db.ts                   # schema and seed data
  hash.ts                 # password hashing
  user.ts                 # user queries
  training.ts             # training queries
```

## Current Limitations

- Password reset, email verification, rate limiting and OAuth are not included.
- Lucia v3 has been deprecated by its author, so a production app should use its own session code or a maintained library.

## Author

[Prince Kakkar](https://github.com/princekakkar34)

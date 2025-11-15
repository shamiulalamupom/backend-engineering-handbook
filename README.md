# Node.js Backend Program Handbook

> From zero to a small production-like API with Node.js & Express.

This repository is a **mini-track** focused only on Node.js backend skills. It mirrors the structure of a larger backend program: chapters, assignments, practice sheets, and student resources — but narrowed down to **Node.js, Express, and basic authentication**.

## Track Overview

By the end, a student should be able to:

- Install and configure a Node.js environment
- Understand how Node.js runs JavaScript outside the browser
- Build JSON APIs with Express
- Implement a simple login system with hashing, salting, and tokens
- Use Postman / HTTP clients to inspect and debug APIs

## Repository Structure

```text
.
├─ 01-nodejs-fundamentals.md
├─ 08-authentication-and-security.md
├─ assignments/
│  ├─ nodejs-fundamentals/
│  │  ├─ assignment-01-cli-basics.md
│  │  └─ assignment-02-mini-todo-cli.md
│  ├─ expressjs-foundation/
│  │  ├─ assignment-01-notes-api.md
│  │  └─ assignment-02-guestbook-api.md
│  └─ authentication-and-security/
│     ├─ assignment-01-password-hashing.md
│     └─ assignment-02-token-auth.md
├─ practice-sheets/
│  ├─ nodejs-fundamentals-practice-sheet.md
│  ├─ expressjs-foundation-practice-sheet.md
│  └─ authentication-and-security-practice-sheet.md
└─ student-resources/
   ├─ nodejs-learning-path.md
   ├─ tools-and-setup.md
   └─ checklists-and-templates.md
```

## How to Use This Handbook

For each module:

1. **Read the chapter**
   - `01-nodejs-fundamentals.md`
   - `08-authentication-and-security.md`
2. **Do the assignment(s) for that chapter** in `assignments/<module>/`
3. **Drill with practice sheets** from `practice-sheets/`
4. **Use student-resources** for extra reading, tools, and checklists

## Suggested Order

1. `01-nodejs-fundamentals.md`
   - Assignments: `nodejs-fundamentals/`, `expressjs-foundation/`
   - Practice sheets: `nodejs-fundamentals-practice-sheet.md`, `expressjs-foundation-practice-sheet.md`
2. `08-authentication-and-security.md`
   - Assignments: `authentication-and-security/`
   - Practice sheet: `authentication-and-security-practice-sheet.md`
3. `08-authentication-and-security.md`
   - Assignments: `authentication-and-security/`
   - Practice sheet: `authentication-and-security-practice-sheet.md`

## Progress Tracking

Keep a simple markdown file `my-progress.md` in your own fork:

```md
# My Node.js Backend Journey

## Week 1 – Node Basics
- [ ] Installed Node.js (LTS)
- [ ] Ran hello.js
- [ ] Finished CLI basics assignment

## Week 2 – Express Fundamentals
- [ ] Built notes API
- [ ] Implemented proper status codes

## Week 3 – Auth & Security
- [ ] Implemented hashed passwords
- [ ] Implemented salted registration
- [ ] Implemented token-based auth with middleware
```

You can extend this repo with more chapters, languages, or advanced topics as your curriculum grows.

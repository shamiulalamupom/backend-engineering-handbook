# 06 – Express.js Foundation

> Goal: Build a small HTTP JSON API using Express.

---

## Learning Objectives

By the end of this chapter, students should be able to:

- Create a basic Express server
- Define GET and POST routes
- Parse JSON request bodies
- Return JSON responses with status codes
- Understand what middleware is

---

## Prerequisites

- Chapter 03: Node.js Fundamentals
- Able to run `npm init` and install packages

---

## 1. Project Setup

Create a new folder:

```bash
mkdir express-basics
cd express-basics
npm init -y
npm install express
```

Create `server.js` with a minimal Express app:

```js
// server.js
const express = require("express");
const app = express();

// Middleware to parse JSON bodies
app.use(express.json());

app.get("/", (req, res) => {
  res.send("Hello from Express!");
});

app.listen(3000, () => {
  console.log("Server started on http://localhost:3000");
});
```

Run:

```bash
node server.js
```

Open `http://localhost:3000` in the browser.

Explain:

- `express()` creates an app instance.
- `app.use(express.json())` parses JSON body into `req.body`.
- `app.get("/", handler)` handles GET requests on `/`.

---

## 2. Basic Routes

Add a few routes:

```js
// Health check
app.get("/ping", (req, res) => {
  res.status(200).json({ message: "pong" });
});

// Route with URL parameter
app.get("/hello/:name", (req, res) => {
  const name = req.params.name;
  res.json({ message: `Hello, ${name}!` });
});

// Echo route with POST
app.post("/echo", (req, res) => {
  const body = req.body;
  res.status(201).json({ received: body });
});
```

Key concepts:

- `req.params` – URL params like `/hello/:name`
- `req.body` – JSON body (only works because of `express.json()` middleware)
- `res.status(code)` – set HTTP status
- `res.json(obj)` – send JSON

---

## 3. In-Memory Data Example

Let’s create a tiny notes API in memory (no DB yet):

```js
let notes = [];
let nextId = 1;

app.get("/notes", (req, res) => {
  res.json(notes);
});

app.post("/notes", (req, res) => {
  const { title, content } = req.body;

  if (!title || !content) {
    return res.status(400).json({ error: "title and content are required" });
  }

  const note = { id: nextId++, title, content };
  notes.push(note);

  res.status(201).json(note);
});

app.delete("/notes/:id", (req, res) => {
  const id = Number(req.params.id);
  const initialLength = notes.length;

  notes = notes.filter((n) => n.id !== id);

  if (notes.length === initialLength) {
    return res.status(404).json({ error: "Note not found" });
  }

  res.status(204).send();
});
```

“In-memory” means the data will be lost when the server restarts. It’s okay for learning and prototypes, not for real production.

---

## 4. Middleware (Concept)

Middleware is:

> A function that runs **before** your route handler and can read/modify `req` and `res`.

Example: simple logger:

```js
function requestLogger(req, res, next) {
  console.log(`${req.method} ${req.url}`);
  next(); // important to move to next middleware/route
}

app.use(requestLogger);
```

Now every request will be logged.

---

## Hands-On Labs

### Lab 1 – Basic API

Build a small API:

- `GET /status` → `{ status: "ok", uptime: <seconds> }`
- `GET /time` → `{ now: "<ISO timestamp>" }`

### Lab 2 – Books API (In-Memory)

Create routes:

- `GET /books` – list all
- `POST /books` – create, fields: `title`, `author`
- `GET /books/:id` – get one
- `DELETE /books/:id` – delete one

No DB, just arrays.

---

## Litmus Test

You’re ready to move on when you can:

- [ ] Start an Express server without looking at the code
- [ ] Explain what `app.use(express.json())` does
- [ ] Create at least 3 routes with different methods (GET, POST, DELETE)
- [ ] Use `res.status().json()` confidently

---

## Mini Project – Simple Guestbook API

Requirements:

- `GET /messages` – list all messages
- `POST /messages` – add a message (fields: `author`, `text`)
- Messages stored in memory
- Use a logger middleware
- Return proper status codes (400 on validation errors)

---

## Discussion Questions

- Why use a framework (Express) instead of the built-in `http` module?
- What problems will you hit if you keep everything in memory?
- How would you explain the concept of a “route” to a non-technical person?

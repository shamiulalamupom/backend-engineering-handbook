# 01 – Node.js & Express Fundamentals

> Goal: Understand Node.js, run simple scripts and modules, and build basic APIs with Express.

---

## Learning Objectives

By the end of this chapter, you should be able to:

- Explain in one sentence what Node.js is
- Install Node.js and check the version
- Run a JavaScript file with `node file.js`
- Use `require()` and `module.exports` to split code into files
- Use basic built-in modules like `fs` and `path`
- Create a basic Express server and define GET/POST routes
- Parse JSON request bodies and return JSON responses with status codes
- Describe how middleware works in Express

---

## Prerequisites

- Basic JavaScript (variables, functions, conditionals, loops)
- Ability to use a terminal / command line (cd, ls, mkdir, etc.)
- Comfortable running `npm init` and installing packages with npm

---

## Part I – Node.js Fundamentals

### 1. What is Node.js?

Very short version:

> Node.js is a JavaScript runtime that lets you run JS **outside the browser**, often used to build backend servers and tools.

Key ideas for beginners:

- Node.js uses the **V8** engine (the same as Chrome).
- It's **single-threaded**, event-driven (the event loop).
- You use **NPM** (Node Package Manager) to install libraries.

---

### 2. Installing Node.js

Steps (Windows/macOS/Linux):

1. Go to `https://nodejs.org`
2. Install the **LTS** version.
3. Open a terminal and run:

```bash
node -v
npm -v
```

If you see versions (like `v22.x.x` and `10.x.x`), you're good.

---

### 3. Your First Node.js Script

Create a folder:

```bash
mkdir node-fundamentals
cd node-fundamentals
```

Create `hello.js`:

```js
// hello.js
console.log("Hello from Node.js!");
```

Run it:

```bash
node hello.js
```

Explain:

- `node` is the runtime.
- It reads the file and executes JavaScript line by line.

---

### 4. Modules: `require()` and `module.exports`

We rarely keep all code in a single file. Node.js uses a module system.

#### Example: Math utilities

Create `math.js`:

```js
// math.js
function add(a, b) {
  return a + b;
}

function multiply(a, b) {
  return a * b;
}

module.exports = {
  add,
  multiply,
};
```

Create `index.js`:

```js
// index.js
const math = require("./math");

console.log("2 + 3 =", math.add(2, 3));
console.log("4 * 5 =", math.multiply(4, 5));
```

Run:

```bash
node index.js
```

---

### 5. Built-In Modules: `fs` and `path`

Node ships with many built-in modules. Two you'll use constantly:

#### `fs` – File System

```js
// read-file.js
const fs = require("fs");

fs.readFile("hello.js", "utf8", (err, data) => {
  if (err) {
    console.error("Error reading file:", err);
    return;
  }
  console.log("File content:");
  console.log(data);
});
```

#### `path` – File Paths

```js
// path-demo.js
const path = require("path");

const fullPath = path.join(__dirname, "hello.js");
console.log("Full path:", fullPath);
```

Explain:

- `__dirname` = current folder of the file.
- `path.join` builds a correct path for the OS.

---

### Hands-On Labs

#### Lab 1 – Simple Greeter Script

**Goal:** Ask the user's name via command line argument and greet them.

Example:

```bash
node greeter.js Shamiul
# Output: Hello, Shamiul!
```

Hints:

```js
// greeter.js
const name = process.argv[2]; // third arg in the command line
console.log("Hello,", name + "!");
```

---

#### Lab 2 – Mini Calculator

**Goal:** Build `calc.js`:

```bash
node calc.js add 2 3
# 5

node calc.js multiply 4 5
# 20
```

Requirements:

- Use `process.argv` to read operation + numbers.
- Put your math functions in a separate `math.js` file.
- Import with `require()`.

---

### Litmus Test (Self-Check)

Before moving to Express, you should be able to:

- [ ] Explain what Node.js is to a non-technical friend
- [ ] Run any `.js` file with `node file.js`
- [ ] Create your own module and import it using `require()`
- [ ] Use `fs.readFile` to read a file
- [ ] Use `path.join` with `__dirname`

If you get stuck on any of these, do the labs again and write your own variations.

---

### Mini Project – Command Line To-Do

Scope for a beginner:

- `todo.js add "Buy milk"`
- `todo.js list`
- `todo.js done 1`

Store tasks in a simple JSON file (`tasks.json`), use `fs.readFile` and `fs.writeFile`.

---

### Discussion Questions

- Why do we need a runtime like Node.js if browsers can already run JS?
- What's the difference between a built-in module and an NPM package?
- When would you split code into multiple modules/files?

---

## Part II – Express.js Foundation

### 1. Project Setup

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

### 2. Basic Routes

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

### 3. In-Memory Data Example

Let's create a tiny notes API in memory (no DB yet):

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

"In-memory" means the data will be lost when the server restarts. It's okay for learning and prototypes, not for real production.

---

### 4. Middleware (Concept)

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

### Hands-On Labs

#### Lab 1 – Basic API

Build a small API:

- `GET /status` ? `{ status: "ok", uptime: <seconds> }`
- `GET /time` ? `{ now: "<ISO timestamp>" }`

#### Lab 2 – Books API (In-Memory)

Create routes:

- `GET /books` – list all
- `POST /books` – create, fields: `title`, `author`
- `GET /books/:id` – get one
- `DELETE /books/:id` – delete one

No DB, just arrays.

---

### Litmus Test (Express Self-Check)

You're ready to move on when you can:

- [ ] Start an Express server without looking at the code
- [ ] Explain what `app.use(express.json())` does
- [ ] Create at least 3 routes with different methods (GET, POST, DELETE)
- [ ] Use `res.status().json()` confidently

---

### Mini Project – Simple Guestbook API

Requirements:

- `GET /messages` – list all messages
- `POST /messages` – add a message (fields: `author`, `text`)
- Messages stored in memory
- Use a logger middleware
- Return proper status codes (400 on validation errors)

---

### Discussion Questions

- Why use a framework (Express) instead of the built-in `http` module?
- What problems will you hit if you keep everything in memory?
- How would you explain the concept of a "route" to a non-technical person?

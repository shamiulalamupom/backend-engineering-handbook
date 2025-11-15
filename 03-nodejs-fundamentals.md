# 03 – Node.js Fundamentals

> Goal: Understand what Node.js is and be able to run simple scripts and modules.

---

## Learning Objectives

By the end of this chapter, you should be able to:

- Explain in one sentence what Node.js is
- Install Node.js and check the version
- Run a JavaScript file with `node file.js`
- Use `require()` and `module.exports` to split code into files
- Use basic built-in modules like `fs` and `path`

---

## Prerequisites

- Basic JavaScript (variables, functions, conditionals, loops)
- Ability to use a terminal / command line (cd, ls, mkdir, etc.)

---

## 1. What is Node.js?

Very short version:

> Node.js is a JavaScript runtime that lets you run JS **outside the browser**, often used to build backend servers and tools.

Key ideas for beginners:

- Node.js uses the **V8** engine (the same as Chrome).
- It’s **single-threaded**, event-driven (the event loop).
- You use **NPM** (Node Package Manager) to install libraries.

---

## 2. Installing Node.js

Steps (Windows/macOS/Linux):

1. Go to `https://nodejs.org`
2. Install the **LTS** version.
3. Open a terminal and run:

```bash
node -v
npm -v
```

If you see versions (like `v22.x.x` and `10.x.x`), you’re good.

---

## 3. Your First Node.js Script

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

## 4. Modules: `require()` and `module.exports`

We rarely keep all code in a single file. Node.js uses a module system.

### Example: Math utilities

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

## 5. Built-In Modules: `fs` and `path`

Node ships with many built-in modules. Two you’ll use constantly:

### `fs` – File System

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

### `path` – File Paths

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

## Hands-On Labs

### Lab 1 – Simple Greeter Script

**Goal:** Ask the user’s name via command line argument and greet them.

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

### Lab 2 – Mini Calculator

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

## Litmus Test (Self-Check)

Before moving to Express, you should be able to:

- [ ] Explain what Node.js is to a non-technical friend
- [ ] Run any `.js` file with `node file.js`
- [ ] Create your own module and import it using `require()`
- [ ] Use `fs.readFile` to read a file
- [ ] Use `path.join` with `__dirname`

If you’re stuck on any of these, do the labs again and write your own variations.

---

## Mini Project – Command Line To-Do

Scope for a beginner:

- `todo.js add "Buy milk"`
- `todo.js list`
- `todo.js done 1`

Store tasks in a simple JSON file (`tasks.json`), use `fs.readFile` and `fs.writeFile`.

---

## Discussion Questions

- Why do we need a runtime like Node.js if browsers can already run JS?
- What’s the difference between a built-in module and an NPM package?
- When would you split code into multiple modules/files?

# Practice Sheet – Node.js Fundamentals

Use this sheet as quick drills. Try to answer without looking at notes first.

---

## Section 1 – Concepts (Short Answers)

1. What is Node.js in one sentence?
2. What command shows the installed Node version?
3. What is the difference between `node` and `npm`?
4. What does `module.exports` do?
5. What is `__dirname`?

---

## Section 2 – Commands

Write the exact command for each task:

1. Run a file `app.js` with Node.
2. Initialize a new Node project with default `package.json`.
3. Install a package `lodash` as a dependency.
4. Run the script `"start": "node server.js"` defined in `package.json`.
5. Install `nodemon` as a dev dependency.

---

## Section 3 – Code Comprehension

### Question 1

```js
// file: utils.js
function shout(text) {
  return text.toUpperCase();
}

module.exports = { shout };
```

```js
// file: main.js
const utils = require("./utils");

console.log(utils.shout("hello"));
```

- What will be printed?
- What happens if you forget `./` in `require("./utils")`?

### Question 2

```js
const fs = require("fs");

fs.readFile("data.txt", "utf8", (err, data) => {
  if (err) {
    console.error("Error reading file");
    return;
  }
  console.log("Content:", data);
});
```

- When will `"Content:"` be printed relative to other `console.log`s in your program?
- Why is there an `if (err)` check?

---

## Section 4 – Mini Exercises

1. Write a script that prints all command line arguments (except `node` and the file name).
2. Write a script that takes two numbers as arguments and prints the larger one.
3. Write a script that reads a JSON file `config.json` and prints one specific field.

Use these as warmups before coding sessions.

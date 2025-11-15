# Assignment 01 – CLI Basics & Node Runtime

## Objective

Get comfortable with:

- Running Node scripts from the terminal
- Using `process.argv`
- Splitting code into multiple files

## Tasks

### Task 1 – Hello Node

1. Create a folder `node-assignment-01/`.
2. Inside, create `hello.js` that prints:
   - `"Hello from Node.js assignments!"`
   - Your name on a second line.

Run it with:

```bash
node hello.js
```

### Task 2 – Greeter Script

Create `greeter.js`:

- The script takes a name from the command line.
- If no name is provided, it prints: `"Usage: node greeter.js <name>"`.
- If a name is provided, it prints: `"Hello, <name>!"`.

Examples:

```bash
node greeter.js
# Usage: node greeter.js <name>

node greeter.js Alice
# Hello, Alice!
```

### Task 3 – Simple Calculator

Create two files:

- `math.js` – exports `add(a, b)` and `multiply(a, b)`
- `calc.js` – CLI wrapper

Requirements for `calc.js`:

- Usage: `node calc.js <operation> <a> <b>`
- `<operation>` is `"add"` or `"multiply"`
- `<a>` and `<b>` are numbers
- Print a helpful error message for invalid input

Examples:

```bash
node calc.js add 2 3
# 5

node calc.js multiply 4 5
# 20

node calc.js divide 4 2
# Unknown operation: divide
```

## Deliverables

- Folder: `node-assignment-01/`
- Files: `hello.js`, `greeter.js`, `math.js`, `calc.js`
- Add a short `README.md` in that folder explaining how to run each script.

## Grading Rubric (Self-Check)

- [ ] All scripts run without errors
- [ ] Edge cases handled (missing args, wrong operation)
- [ ] Code is readable and uses functions
- [ ] You can explain how `process.argv` works

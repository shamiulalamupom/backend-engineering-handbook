# Assignment 02 – Mini To-Do CLI

## Objective

Build a tiny command-line To-Do manager using Node.js and the `fs` module.

## Requirements

- Data must be stored in a JSON file `tasks.json` in the same folder.
- The tool must support at least:

```bash
node todo.js add "Buy milk"
node todo.js list
node todo.js done 1
```

## Detailed Specs

### Command: add

- Command: `node todo.js add "<task description>"`
- Append a new task to `tasks.json`.
- Each task should have:
  - `id` (number)
  - `text` (string)
  - `done` (boolean, default `false`)

### Command: list

- Command: `node todo.js list`
- Print all tasks to the console in a readable format, for example:

```text
[ ] 1. Buy milk
[x] 2. Finish homework
```

### Command: done

- Command: `node todo.js done <id>`
- Mark the task with that `id` as done.
- If no such task exists, show: `"Task not found"`.

### Extra (Optional)

- Add `node todo.js clear-done` to remove all completed tasks.
- Add color to output using a package like `chalk` (optional).

## Hints

- Use `fs.readFile` and `fs.writeFile` (or `fs.promises`) to manage `tasks.json`.
- Always handle the case where `tasks.json` does not exist yet (start with an empty array).

## Deliverables

- Folder: `node-assignment-02/`
- Files: `todo.js`, `tasks.json` (auto-created), `README.md`
- `README.md` should include example commands and output.

## Grading Rubric (Self-Check)

- [ ] All three commands work (`add`, `list`, `done`)
- [ ] Data persists between runs (thanks to `tasks.json`)
- [ ] Proper errors when ids are invalid
- [ ] Code is split into small functions, not one giant function

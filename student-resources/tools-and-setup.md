# Tools & Setup for Node.js Backend

## Core Tools

- **Node.js LTS** – core runtime.
- **VS Code** – main editor (or any editor you like).
- **Git** – version control.
- **Postman / Insomnia / Thunder Client** – for testing APIs.
- **Browser DevTools** – for checking network requests.

## Recommended VS Code Extensions

- ES7+ JavaScript/React Snippets (even if you only use JS)
- Prettier – Code formatter
- REST Client (optional, for making HTTP requests from `.http` files)
- GitLens – Git history in VS Code

## Suggested Folder/Project Habits

- One project per folder.
- Keep `src/` for code when apps get bigger.
- Put configuration in `.env` (but never commit it).
- Always create a `README.md` explaining how to run the project.

## Good Defaults

- Use `npm init -y` to get started quickly.
- Add `"start": "node server.js"` in `package.json` when building APIs.
- Use `nodemon` in development: `"dev": "nodemon server.js"`.

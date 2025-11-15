# Assignment 01 – Notes API with Express

## Objective

Build a basic REST-style API using Express with in-memory storage.

## Functional Requirements

Implement the following endpoints:

1. `GET /notes`
   - Return all notes as JSON.
2. `POST /notes`
   - Body: `{ "title": string, "content": string }`
   - Validate both fields are present.
   - Create a note with an auto-incremented `id`.
   - Return `201` and the created note.
3. `GET /notes/:id`
   - Return the note with the given `id`.
   - If not found, return `404`.
4. `DELETE /notes/:id`
   - Delete the note with the given `id`.
   - Return `204` on success, `404` if not found.

## Non-Functional Requirements

- Use `express.json()` for body parsing.
- Add a simple logger middleware that prints method + URL.
- Use proper HTTP status codes (no random `200` everywhere).

## Example Response

```json
// GET /notes
[
  { "id": 1, "title": "First note", "content": "Hello" },
  { "id": 2, "title": "Second note", "content": "World" }
]
```

## Suggested File Structure

```text
express-assignment-01/
├─ server.js
└─ README.md
```

## Deliverables

- Running Express server on `http://localhost:3000`
- Documented endpoints in `README.md`
- Screenshots from Postman or curl (optional) in the README

## Grading Rubric (Self-Check)

- [ ] All 4 endpoints are implemented
- [ ] Error cases return correct status codes
- [ ] Logger middleware is used
- [ ] Code is readable (no copy-paste chaos)

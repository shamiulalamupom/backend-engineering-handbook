# Assignment 02 – Guestbook API

## Objective

Extend your Express skills by building a mini guestbook API with validation and filtering.

## Functional Requirements

Implement endpoints:

1. `GET /messages`
   - Return all messages.
   - Support query param `author` to filter:
     - `GET /messages?author=Alice` returns only Alice's messages.

2. `POST /messages`
   - Body: `{ "author": string, "text": string }`
   - Validate:
     - `author` is not empty
     - `text` length between 3 and 280 characters
   - Add fields:
     - `id` (number)
     - `createdAt` (ISO string)

3. `DELETE /messages/:id`
   - Delete message by id.
   - Return `204` or `404` if not found.

## Non-Functional Requirements

- Reuse or improve your logger middleware.
- Add a simple `errorHandler` middleware:
  - Catches thrown errors and returns `{ error: "message" }` with proper status.
- Keep data in memory for now.

## Suggested File Structure

```text
express-assignment-02/
├─ server.js
├─ middlewares/
│  ├─ logger.js
│  └─ errorHandler.js
└─ README.md
```

## Deliverables

- API running on `http://localhost:3001` (or any port, but document it)
- Clear README with:
  - All routes
  - Example requests & responses
  - How to start the server

## Grading Rubric (Self-Check)

- [ ] Query filtering works on `GET /messages`
- [ ] Validation rejects bad data with clear errors
- [ ] Error handling middleware is in place
- [ ] Code is split into separate files for readability

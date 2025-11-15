# Practice Sheet – Express.js Foundation

---

## Section 1 – Concepts

1. What is Express.js and why do we use it?
2. What does `app.use(express.json())` enable?
3. What is a "route handler"?
4. What is the difference between `app.get()` and `app.post()`?
5. Why do we prefer `res.status(201).json(...)` instead of `res.send(...)` everywhere?

---

## Section 2 – Identify the Bug

### Question 1

```js
app.post("/users", (req, res) => {
  const user = req.body;
  users.push(user);
  res.json(201).json(user);
});
```

- What is wrong here, and how do you fix it?

### Question 2

```js
app.get("/items/:id", (req, res) => {
  const id = req.query.id;
  const item = items.find((i) => i.id === id);
  res.json(item);
});
```

- What is wrong here, and how do you fix it?

---

## Section 3 – HTTP Status Codes

Match the situation with the correct status code:

1. Resource created successfully.  
2. Client sent invalid data.  
3. Requested resource not found.  
4. Server crashed while processing the request.  
5. Request succeeded, no content to send back.

Options: `200, 201, 204, 400, 404, 500`

---

## Section 4 – Short Coding Prompts

Write the Express route handlers (no full app needed):

1. `GET /health` → returns `{ status: "ok" }`.
2. `POST /login` → expects `{ username, password }` and returns `400` if any field is missing.
3. `GET /search` → reads a query parameter `q` and returns `{ query: q }`.

Use this sheet for quick practice between assignments.

# Assignment 01 – From Plain Passwords to Hashed Passwords

## Objective

Experience the evolution from naive plain-text passwords to hashed passwords using Node.js `crypto`.

## Part 1 – Naive Implementation

1. Create an Express app `auth-assignment-01/`.
2. Hardcode an in-memory users array:

```js
let users = [
  { id: 1, mail: "alice@example.com", pass: "password1" },
  { id: 2, mail: "bob@example.com", pass: "password2" },
];
```

3. Implement `POST /login` with plain-text comparison.
4. Verify with Postman that it works.

> This is **intentionally insecure**.

## Part 2 – Hashing

1. Replace `pass` with `passwordHash` in the user objects.
2. Use SHA-256 (`crypto.createHash("sha256")`) to pre-hash their passwords.
3. Update `POST /login` to:

   - Hash the incoming `password`
   - Compare to `passwordHash`

4. Confirm login still works.

## Part 3 – New Registration with Hashing

Add `POST /register`:

- Body: `{ "mail": string, "password": string }`
- Validate mail doesn’t already exist.
- Hash the password before storing.
- Store new user in the in-memory array.

## Deliverables

- Folder: `auth-assignment-01/`
- Routes: `/login`, `/register`
- README describing:
  - How plain-text worked
  - How & why you moved to hashing

## Grading Rubric (Self-Check)

- [ ] Plain-text login implemented and tested
- [ ] Hashed login implemented and tested
- [ ] Registration stores hashes, not raw passwords
- [ ] You can explain why hashing is mandatory in real systems

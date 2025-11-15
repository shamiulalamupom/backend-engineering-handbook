# Assignment 02 – Salted Passwords & Token-Based Auth

## Objective

Add per-user salt and a custom token-based authentication layer with a middleware.

## Part 1 – Salted Passwords

Extend your previous assignment or start a new project.

1. Maintain a `usersWithSalt` object keyed by username or mail.
2. Implement:

   - `POST /register` → generates a random salt, returns it to the client.
   - Client hashes `password + salt` (simulate with another Node script or manually for now).
   - `POST /completeRegister` → receives `{ username, password }` where `password` is the salted hash and stores it.

3. Implement `POST /login-salted` that expects the salted hash and compares against stored `password`.

## Part 2 – Token Generation

1. On successful login (plain or salted), generate a token object:

```js
{
  _id,
  user,
  createdAt,
  expireAt,
  deviceFingerprint,
  active,
  signature
}
```

2. Store tokens in an in-memory array.
3. Implement `POST /login-token` that returns the token to the client.

## Part 3 – Auth Middleware & Protected Route

1. Implement `authMiddleware` that:

   - Reads headers:
     - `x-auth-token-id`
     - `x-auth-token-signature`
   - Validates:
     - Token exists
     - Not expired
     - Matches device fingerprint
     - Signature is correct

2. Add route `GET /me` that returns the logged-in user when the middleware passes.

3. Add route `POST /logout` that sets `token.active = "false"`.

## Deliverables

- Folder: `auth-assignment-02/`
- Routes: `/register`, `/completeRegister`, `/login-salted`, `/login-token`, `/me`, `/logout`
- README with:
  - Explanation of salt
  - Explanation of token structure
  - Diagrams or flow descriptions (optional but recommended)

## Grading Rubric (Self-Check)

- [ ] Salt is unique per user
- [ ] Tokens have expiration and can be invalidated
- [ ] Protected route rejects invalid/missing tokens
- [ ] You can describe the full login → token → protected route flow in your own words

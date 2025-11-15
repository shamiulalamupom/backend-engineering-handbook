# 08 – Authentication & Security Basics

> Goal: Implement a simple auth system step by step and understand why each step exists.

⚠️ This chapter is for **learning** only.  
Real production auth should use battle-tested libraries (bcrypt/argon2, JWT, OAuth, etc.).

---

## Learning Objectives

By the end of this chapter, students should be able to:

- Explain the difference between authentication and authorization
- Implement a naive login (plain password – for learning)
- Hash passwords using `crypto` (and understand why hashing is needed)
- Add per-user salt and explain what it protects against
- Generate a simple signed token and check it on later requests

---

## Prerequisites

- 06 – Express.js Foundation
- Comfortable with basic routes and JSON

---

## 1. Naive Login (Super Insecure – Teaching Only)

### 1.1. Setup

Start from a minimal Express server:

```js
// auth-server.js
const express = require("express");
const app = express();

app.use(express.json());

let users = [
  { id: 1, mail: "test@test.com", pass: "azerty" },
  { id: 2, mail: "test2@test.com", pass: "azerty2" },
];

app.get("/", (req, res) => {
  res.send("Auth API");
});

app.listen(3000, () => {
  console.log("Server running on http://localhost:3000");
});
```

### 1.2. Plain Login Route

```js
app.post("/login", (req, res) => {
  const { mail, password } = req.body;

  const user = users.find((u) => u.mail === mail);

  if (!user || user.pass !== password) {
    return res.status(401).json({ error: "Invalid credentials" });
  }

  res.status(200).json({ id: user.id, mail: user.mail });
});
```

This is how we think about login logic, BUT:

- Password is stored in plain text
- If the DB leaks, all user passwords are exposed

Never acceptable in real life, only for learning flow.

---

## 2. Hashing Passwords (Without Salt Yet)

### 2.1. In-Memory Hashed Users

Move to a better idea: hash the password.

```js
const crypto = require("crypto");

const usersHashed = {
  user1: {
    id: 1,
    username: "john_doe",
    // hash of "securepassword"
    password: crypto.createHash("sha256").update("securepassword").digest("hex"),
  },
  user2: {
    id: 2,
    username: "jane_smith",
    // hash of "anothersecurepassword"
    password: crypto
      .createHash("sha256")
      .update("anothersecurepassword")
      .digest("hex"),
  },
};
```

### 2.2. Hashing on Login

```js
app.post("/login-hash-only", (req, res) => {
  const { username, password } = req.body;

  const user = Object.values(usersHashed).find((u) => u.username === username);
  if (!user) {
    return res.status(401).json({ error: "Invalid credentials" });
  }

  const hashedInputPassword = crypto
    .createHash("sha256")
    .update(password)
    .digest("hex");

  if (hashedInputPassword !== user.password) {
    return res.status(401).json({ error: "Invalid credentials" });
  }

  res.status(200).json({ id: user.id, username: user.username });
});
```

Hashing is better than plain text, but without salt:

- Same password → same hash for all users
- Easy to attack with precomputed rainbow tables

---

## 3. Getting to Know Salt (Two-Step Registration Flow)

Introduce `salt` per user and a **two-step registration**:

1. Client asks for salt for a given username.
2. Client hashes password + salt and sends it.
3. Server stores only `salt` and `hashedPassword`.

### 3.1. Data Structure with Salt

```js
const usersWithSalt = {};
// Example structure after registration:
// usersWithSalt["john_doe"] = {
//   id: 1,
//   username: "john_doe",
//   salt: "<random-hex>",
//   password: "<salted-hash>",
// };
```

### 3.2. `/getSalt` – Ask for User’s Salt

```js
app.post("/getSalt", (req, res) => {
  const { username } = req.body;
  const user = usersWithSalt[username];

  if (!user) {
    return res.status(404).json({ error: "User not found" });
  }

  res.status(200).json({ salt: user.salt });
});
```

### 3.3. `/register` – Start Registration (Generate Salt)

```js
app.post("/register", (req, res) => {
  const { username } = req.body;

  if (usersWithSalt[username]) {
    return res.status(400).json({ error: "User already exists" });
  }

  const salt = crypto.randomBytes(16).toString("hex");

  const newUser = {
    id: Object.keys(usersWithSalt).length + 1,
    username,
    password: "",
    salt,
  };

  usersWithSalt[username] = newUser;

  // Client will now hash(password + salt) and call /completeRegister
  res.status(200).json({ salt });
});
```

### 3.4. `/completeRegister` – Client Sends Salted Hash

```js
app.post("/completeRegister", (req, res) => {
  const { username, password } = req.body;
  // Here `password` is already salted+hashed on the client

  const user = usersWithSalt[username];

  if (!user) {
    return res.status(400).json({ error: "User not found for completion" });
  }

  user.password = password;

  res
    .status(201)
    .json({ id: user.id, username: user.username, registered: true });
});
```

### 3.5. `/login-salted` – Login with Salted Hash

```js
app.post("/login-salted", (req, res) => {
  const { username, password } = req.body;
  // Here `password` is salted+hashed by the client

  const user = usersWithSalt[username];

  if (!user || user.password !== password) {
    return res.status(401).json({ error: "Invalid credentials" });
  }

  res.status(200).json({ id: user.id, username: user.username });
});
```

Each user has their own `salt`:

- Attackers must crack hashes one by one.
- Still simplified (no bcrypt/argon2, no key stretching), but conceptually correct.

---

## 4. Generating Auth Tokens

Now give the user a token after successful login.

We’ll make a very simple signed token (not JWT, just a plain object).

### 4.1. Token Data Structure

```js
const tokens = [];

function generateDeviceFingerprint(req) {
  // Very naive example – in real life, use user-agent + IP + etc.
  return req.headers["user-agent"] || "unknown-device";
}
```

### 4.2. Token Creation on Login

Use the simple array-based user version for this demo:

```js
let simpleUsers = [
  { id: 1, mail: "test@test.com", pass: "azerty" },
  { id: 2, mail: "test2@test.com", pass: "azerty2" },
];

app.post("/login-token", (req, res) => {
  const { mail, password } = req.body;
  const user = simpleUsers.find((u) => u.mail === mail);

  if (!user || user.pass !== password) {
    return res.status(401).json({ error: "Invalid password." });
  }

  const token = {
    _id: crypto.randomBytes(16).toString("hex"),
    user: user.mail,
    createdAt: Date.now(),
    expireAt: Date.now() + 30 * 24 * 3600 * 1000, // 30 days
    deviceFingerprint: generateDeviceFingerprint(req),
    active: "true",
    signature: "",
  };

  // signature = hash of token fields
  const rawToSign =
    token._id +
    token.user +
    token.createdAt +
    token.expireAt +
    token.deviceFingerprint +
    token.active;

  token.signature = crypto.createHash("sha256").update(rawToSign).digest("hex");

  tokens.push(token);

  res.status(200).json({ mail: user.mail, token });
});
```

Token contains:

- Basic info (`user`, `createdAt`, `expireAt`)
- `deviceFingerprint` (very simplified)
- `signature` to detect tampering

---

## 5. Using the Token – Protected Route Example

Create middleware to validate the token.

### 5.1. Token Verification Middleware

```js
function authMiddleware(req, res, next) {
  const tokenId = req.header("x-auth-token-id");
  const tokenSignature = req.header("x-auth-token-signature");
  const deviceFingerprint = generateDeviceFingerprint(req);

  if (!tokenId || !tokenSignature) {
    return res.status(401).json({ error: "Missing auth token" });
  }

  const token = tokens.find((t) => t._id === tokenId && t.active === "true");

  if (!token) {
    return res.status(401).json({ error: "Invalid token" });
  }

  if (token.expireAt < Date.now()) {
    return res.status(401).json({ error: "Token expired" });
  }

  if (token.deviceFingerprint !== deviceFingerprint) {
    return res.status(401).json({ error: "Device mismatch" });
  }

  const rawToSign =
    token._id +
    token.user +
    token.createdAt +
    token.expireAt +
    token.deviceFingerprint +
    token.active;

  const expectedSignature = crypto
    .createHash("sha256")
    .update(rawToSign)
    .digest("hex");

  if (expectedSignature !== tokenSignature) {
    return res.status(401).json({ error: "Invalid token signature" });
  }

  // Attach user info to request for downstream handlers
  req.authUser = token.user;

  next();
}
```

### 5.2. Protected Route

```js
app.get("/me", authMiddleware, (req, res) => {
  res.json({ user: req.authUser });
});
```

Client flow:

1. Login via `/login-token`, store `token._id` and `token.signature`.
2. Set headers:
   - `x-auth-token-id: <token._id>`
   - `x-auth-token-signature: <token.signature>`
3. Call `/me` and get user info.

---

## Hands-On Labs

### Lab 1 – Naive Login

- Implement `/login` with plain-text passwords (just to understand flow).
- Return a simple message `{ loggedIn: true }` on success.

### Lab 2 – Hashed Passwords

- Convert your users store to hashed passwords using `crypto.createHash("sha256")`.
- Update `/login` to hash the incoming password and compare with stored hash.

### Lab 3 – Add Salt

- Add `salt` to each user.
- Implement `/register`, `/completeRegister`, and `/login-salted` as shown.
- Simulate client-side hashing in a Node script or Postman pre-request script.

### Lab 4 – Simple Token Auth

- Implement `/login-token` that returns a token object.
- Implement `authMiddleware` and `/me`.
- Add `/logout` which sets `token.active = "false"`.

---

## Litmus Test

You’re ready to go deeper into security when you can:

- [ ] Explain why plain-text passwords are bad
- [ ] Explain what hashing is and why we hash passwords
- [ ] Explain what a salt is and what problem it solves
- [ ] Implement a simple token-based auth flow end-to-end

---

## Discussion Questions

- Why do real systems use bcrypt/argon2 instead of simple SHA-256?
- What happens if you forget to expire tokens?
- How would you store tokens in a database instead of an array?
- What is the difference between sessions (cookies) and token-based auth?

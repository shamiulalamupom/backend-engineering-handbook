# Practice Sheet – Authentication & Security Basics

---

## Section 1 – Concepts

1. What is the difference between **authentication** and **authorization**?
2. Why is storing plain-text passwords a disaster?
3. What is a hash function?
4. What is a salt and why do we add it to passwords?
5. What is the purpose of an auth token?

---

## Section 2 – True or False

1. `SHA-256(password)` is safe enough for production password hashing.  
2. Two users with the same password should have the same stored hash.  
3. Tokens should have an expiration time.  
4. Logging sensitive data (like passwords) is acceptable in development.  
5. A token without any signature can be trusted if it "looks random".  

Mark each as `T` or `F` and justify in one line.

---

## Section 3 – Scenarios

1. Your database leaks. You had plain text passwords. What happens next and what are the consequences?
2. Your tokens never expire. What risks does this create?
3. A user copies their token and sends it to a friend. What can the friend do with it?

---

## Section 4 – Short Coding Prompts

1. Write pseudo-code for a `/login` route that:
   - Looks up a user by email.
   - Hashes the incoming password.
   - Compares it with `passwordHash`.
   - Returns a generic error message on failure (don’t reveal if the email exists).

2. Sketch a token object you would use in your own app. Which fields would you store inside?

Keep this sheet near you while working on the auth assignments.

# Short Response: Databases Checkpoint

Answer each question below in complete sentences. Aim for 3–5 sentences per answer — enough to show that you understand the concept, not just that you memorized a definition. Use the exact terms and concepts from the lessons, but write in your own words. Specific examples and analogies are encouraged.

---

## Question 1

What is the difference between **authentication** and **authorization**? Give a concrete example of how a user would encounter each in the context of a fullstack web application.

**Your answer:**

The difference between **authentication** and **authorization**:

 **authentication** is verifying with the server that asks "WHO ARE YOU"  and server checks whether not the credentials are correctly matching the known account then authenticating the user.
 
 **authorization** is telling the user what they are and are not allowed to do. So the credentials entered into the server match that of a known account but they don't allow that account to perform some actions due to the.

## Question 2

Why should passwords **never** be stored as plaintext in a database? Explain what hashing is and its key properties that allow a server to verify a password without ever storing the original?

**Your answer:**

--- passwords should never be stored as plaintext in a database because it causes huge security concerns for any passwords in the database, and one malicious breach in that database due to lack of security measures could cost you the loss of your application or financial concerns.
Hashing is a transformation that turns the input(password) into a fixed-length string(hash) that cannot be reversed, meaning that no original password can be accessed. This whole process is important because the same input will always produce the same hash, and utilizing salt creates an even stronger security measures for passwords in the database.

## Question 3

Explain what it means when we say that "HTTP is stateless"? Explain why cookies are necessary in order to keep users logged-in across multiple sessions and how a server and a client work together to achieve this functionality.

**Your answer:**

--- When we say "HTTP is stateless", we mean that every single request made is independent. The server does not store the previous requests, and causes multiple  requests can come from multiple people and the server would not know where the request came from. Cookies is the root to this issue by assigning an identity to the client with a session token and storing it as a cookie. This same cookie is then attached to future requests after login.

## Question 4

A frontend can hide a "Delete Account" button from users who aren't logged in. Why isn't that enough to protect the `DELETE /api/users/:id` route on the server? What are the two layers of protection that the backend implements to protect against this?

**Your answer:**


That is not enough because hiding the button does not mean that a person could send a request directly to the server using tools.
--- Two layers of protection that the backend implements are authorization and authentication. authorization helps to ask the they have the permission to DELETE by changing id in the URL.
authentication is use to asked if the user is even logged in, if not then its immediately blocked from logging in.


## Question 5

What is **SQL injection**? Explain what makes the code below unsafe, then describe how parameterized queries fix the problem.

```js
// Unsafe — never do this!
pool.query(`SELECT * FROM users WHERE username = '${username}'`);
```

**Your answer:**

---  SQL injection is when a malicious user intentionally creates a SQL query that can accidentally run on the server. this trick could be used to access all information on users. Parameterized queries help by sending the SQL structure and the input separately. When the user tries to type again it does not receive the same treatment this time it is treated as a plain value rather than a SQL.

## Question 6

What problem does the **`/api/auth/me`** endpoint pattern solve? When does the frontend call it and what does it return?

**Your answer:**

--- The problem it solves is that the frontend loses all state after a page refresh, which makes it impossible to know if the user is still logged in. The frontend calls it when the app first loads in order to check if the user has a valid session. The server then either returns the user's information or a 401 error, which redirects the user to the login page.

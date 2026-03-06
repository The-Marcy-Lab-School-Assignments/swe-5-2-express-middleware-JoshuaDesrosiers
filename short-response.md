--render url https://swe-5-2-express-middleware-audi.onrender.com/

# Short Response Questions

Answer each question below in your own words. Aim for 3–5 sentences per answer. Be specific — use the exact terms and concepts from the lesson.

Your responses will each be evaluated out of 6 points. You can earn 3 points for writing quality and 3 points for the accuracy and precision of the technical content per question.

---

## Question 1: Express vs `node:http`

Express is described as a framework that "wraps" `node:http`. What does that mean? Compare how you would handle a `GET /api/users` request in `node:http` versus in Express. What does Express do for you automatically that you had to write manually with `node:http`?

**Your answer here**:

---

A wrapper as it refers to coding is something that abstracts from something else and usually gives us a more accessible or understandable interface. Express abstracts the `node:http` processes by handling some logic for us through a new interface.

For example: `req.method == 'GET'` in `node:http` is handled through `app<ExpressApp>.get(_callback_)`

Instead of checking for a method in our functions and having to write all that out, we handle our methods accordingly through express.


## Question 2: Endpoints, Controllers, and Middleware

What are **controllers** and **middleware** in Express? What are each responsible for and how do they work together to handle incoming requests?

**Your answer here**:

---

Controllers are actual events or request processors that send responses or resources, whereas middleware serves as a pre-processor a function that can be called before the real deal happens. Middleware are first in line to get the request and use `.next()` to pass the information down the line to our controller which uses `res.send()` to complete our processes or fulfill requests.

## Question 3: Query Strings and Route Parameters

How are **query strings** and **route parameters** similar? How are they different? In your answer, provide an example of when you would use each.

**Your answer here**:

---

Query Strings are like query parameters where the URL may point to an API or maybe just a site and the parameter is used broadly as information. Route parameters are what they sound like, they are parameters that contribute to our API routing, they point to specific points of data. It's like if you were to connect a database to react router you are dynamically routing users to pages using the data as a path.

## Question 4: Same-Origin Requests

For API fetch calls from a client-side application, explain the difference between fetching from endpoints with relative paths like `/api/quotes` and fetching from endpoints with a full URL like `https://dog.ceo/api/breeds/image/random`. Why do we not send a fetch using a URL like `http://localhost:8080/api/quotes`?

**Your answer here**:

We fetch either from our client facing or remote server. `/api/quotes` is same origin meaning the client is fetching a request across the same platform hence why a relative path is used, whereas a full URL would imply cross-origin request where a request is being made from one platform to another.

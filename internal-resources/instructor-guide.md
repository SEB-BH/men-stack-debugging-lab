<h1>
  <span class="headline">MEN Stack Debugging Lab</span>
  <span class="subhead">Instructor Guide</span>
</h1>

## Preparation

- Estimated time: 60–75 minutes, including setup.
- Students should already know Express routes, controllers, EJS, forms, Mongoose CRUD, method override and session authentication.
- Publish **service-desk-starter** as a GitHub repository. Insert its HTTPS clone URL into the Setup instructions where indicated (in both the curriculum repo and the starter repo).
- Publish or share this curriculum repository separately. Do not give students the solution repository until after the lab.
- The app begins with the provided MEN auth template. Its auth controller, User model, middleware and auth routes have no intentional defects.
- Use a separate, fresh database for the exercise. Both collections start empty; students create their own records.
- Before class, run the starter and solution with a real MongoDB connection. The checkpoints were tested with Express, EJS and simulated database persistence, including Mongoose schema validation; a live MongoDB server could not run in the test environment.
- The app intentionally does not include a catch-all 404 route, so students can see Express's helpful `Cannot GET` / `Cannot POST` messages.

## Answer key

There are 13 independent, intentional defects. Corrections below are in the order students encounter them.

| # | File | Broken code | Correction |
| --- | --- | --- | --- |
| 1 | `server.js` | `app.get('/ticket', ticketsCtrl.index)` | `app.get('/tickets', ticketsCtrl.index)` |
| 2 | `controllers/tickets.js` | `'tickets/news.ejs'` | `'tickets/new.ejs'` |
| 3 | `views/tickets/new.ejs` | `action="/ticket"` | `action="/tickets"` |
| 4 | `views/tickets/new.ejs` | `name="subjet"` | `name="subject"` |
| 5 | `controllers/tickets.js` (show) | `req.params.id` | `req.params.ticketId` |
| 6 | `views/tickets/show.ejs` | `ticket.owner.userName` | `ticket.owner.username` |
| 7 | `controllers/tickets.js` (edit) | `{ tickets: foundTicket }` | `{ ticket: foundTicket }` |
| 8 | `views/tickets/edit.ejs` | `?_method=PATCH` | `?_method=PUT` |
| 9 | `server.js` | `'/tickets/:ticketId/delete'` (DELETE route) | `'/tickets/:ticketId'` |
| 10 | `controllers/articles.js` (index) | `{ article: foundArticles }` | `{ articles: foundArticles }` |
| 11 | `views/articles/new.ejs` | `include('../partials/nva')` | `include('../partials/nav')` |
| 12 | `controllers/articles.js` (create) | `res.redirect('/article')` | `res.redirect('/articles')` |
| 13 | `server.js` | `'/articles/:articleId/edti'` | `'/articles/:articleId/edit'` |

## Teaching notes

- Bugs 3 and 4 are intentionally on the same action. Once the URL is correct, Mongoose validation is the next error.
- For bug 5, the Show controller returns the error page instead of crashing for a missing document.
- Bug 6 is a visual bug rather than an exception. Encourage students to inspect the data passed to EJS.
- Bug 12 creates the article successfully before redirecting to the wrong URL. Do not have students submit the same article again. Check MongoDB Compass or visit the Knowledge Base.
- The ticket update and delete controllers check ownership on the server. Knowledge Base articles are intentionally shared by all signed-in users.
- The examples are a training app using sample data only, not a production IT ticketing platform.

<!-- Instructor: insert a link to the completed service-desk-solution repository here after the lab. -->

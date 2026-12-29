# Six-week curriculum

Use this as a guided sequence, not a race. Each week combines short study sessions, hands-on practice, a checkpoint, and a mentor conversation. A typical week has four learning days and one review/demo day.

## Week 1 — How the web and the team work

**Goals:** Navigate the terminal, understand files and URLs, use Git safely, and build a static page.

- Day 1: Editor and terminal basics; files, folders, paths, commands, and browser developer tools.
- Day 2: HTML document structure, semantic elements, links, images, forms, and accessible names.
- Day 3: CSS selectors, box model, typography, spacing, Flexbox, and responsive layouts.
- Day 4: Git status/add/commit, branches, remotes, pull requests, and resolving a simple review comment.
- Day 5: Complete the profile page checkpoint and explain the page structure to a mentor.

**Checkpoint:** A responsive profile page with semantic sections, working links, and a form layout. No form backend is required.

## Week 2 — JavaScript, then TypeScript

**Goals:** Express behavior in small functions and model data clearly.

- Day 1: Values, variables, strings, numbers, booleans, arrays, objects, and operators.
- Day 2: Conditions, loops, functions, scope, and readable naming.
- Day 3: DOM events, form input, validation messages, and browser storage.
- Day 4: Modules, async/await, promises, JSON, and handling a failed request.
- Day 5: TypeScript types, interfaces, unions, optional values, and narrowing; finish an interactive app.

**Checkpoint:** A task list or habit tracker that adds, completes, filters, and persists items in browser storage. Explain how invalid input is handled.

## Week 3 — React fundamentals

**Goals:** Build an interface from reusable components and predictable state.

- Day 1: Components, JSX, props, and composition.
- Day 2: State, events, controlled inputs, and derived values.
- Day 3: Rendering lists with stable keys; search and filters.
- Day 4: Effects, data loading, and separating UI from data concerns.
- Day 5: Accessibility pass: labels, keyboard use, focus, headings, and contrast; review the catalog checkpoint.

**Checkpoint:** A searchable catalog with a list, detail view, reusable card, and clear empty state.

## Week 4 — App structure and user flows

**Goals:** Organize a multi-page app and make complete UI flows.

- Day 1: Next.js project structure, routes, layouts, and navigation.
- Day 2: Server and client components at a beginner level; choose the simplest boundary that works.
- Day 3: Forms, validation, and helpful error messages.
- Day 4: Loading, empty, success, and failure states; responsive behavior.
- Day 5: Refactor the catalog into a small multi-page app and present a pull request.

**Checkpoint:** Catalog list and detail routes, plus an add form with client-side validation. Record assumptions in the pull request.

## Week 5 — APIs and data

**Goals:** Understand request/response flow and persist validated data.

- Day 1: HTTP methods, status codes, headers, JSON, and REST resource naming.
- Day 2: Node.js basics and a small API route or server endpoint.
- Day 3: Input validation, consistent error responses, and environment variables.
- Day 4: Relational tables, keys, simple SQL queries, and migrations.
- Day 5: Connect the app to the API and database; review data flow and failure behavior.

**Checkpoint:** List, read, and create operations backed by a local relational database. Keep secrets in local environment configuration and provide a safe example file without values.

## Week 6 — Quality, security and delivery

**Goals:** Improve confidence in changes and ship a usable demo.

- Day 1: Unit and component test basics; test behavior a user can observe.
- Day 2: Integration checks for API validation and common failures.
- Day 3: Security basics: validate on the server, avoid exposing secrets, use least privilege, and treat user input as untrusted.
- Day 4: Production build, deployment basics, logs, and writing a useful README.
- Day 5: Capstone demo, code walkthrough, retrospective, and next learning goals.

**Checkpoint:** Capstone is runnable from documented steps, has a production build, and includes tests for core behavior and server validation.

## Mentor review rubric

For each checkpoint, mark **Ready**, **Needs another pass**, or **Discuss** and give one concrete example.

| Area | Ready when the learner can… |
|---|---|
| Correctness | Demonstrate the requested behavior and explain a meaningful edge case. |
| Clarity | Use understandable names and keep related logic together. |
| Accessibility | Navigate the main flow by keyboard and identify controls with labels. |
| Data handling | Validate user input and show useful loading, empty, and error states. |
| Collaboration | Describe the change in a pull request and respond constructively to feedback. |
| Understanding | Explain the main flow and make a small change without blindly copying a recipe. |

A checkpoint does not need to be perfect. Agree on one focused follow-up when something needs another pass, then let the learner try again.

# Backend Training: Node.js + NestJS

A 10-day introduction to building and testing a small API. Work through the days in order. Use one practice resource, such as learning records, so each day's topic builds on the last.

## Goals

By the end, you should be able to explain an HTTP request, create a small NestJS API, validate input, store data in PostgreSQL, test important behavior, and describe basic security boundaries.

## Suggested setup

Use the Node.js version, package manager, database service, and NestJS project setup selected by your mentor. Keep local credentials in ignored environment files and commit only a placeholder example with no real values.

References: [Node.js Learn](https://nodejs.org/en/learn), [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html), [NestJS Documentation](https://docs.nestjs.com/), [PostgreSQL Tutorial](https://www.postgresql.org/docs/current/tutorial.html).

## Ten-day plan

### Day 1 — JavaScript and TypeScript for the server

- Review functions, arrays, objects, modules, promises, and async/await.
- Use TypeScript types for an input object and a returned result.
- **Exercise:** Write a small in-memory function to add and list learning records.

### Day 2 — Node.js and project structure

- Learn how the runtime executes JavaScript outside the browser.
- Read package scripts, dependencies, environment variables, and module structure.
- **Exercise:** Create the NestJS starter app and identify its entry point and modules.

### Day 3 — HTTP and REST

- Learn URLs, methods, headers, JSON, and common status codes.
- Map resources to routes and separate client requests from server responses.
- **Exercise:** Sketch endpoints for listing, reading, and creating learning records.

### Day 4 — NestJS controllers and services

- Learn modules, controllers, providers, and dependency injection.
- Keep request handling separate from business rules.
- **Exercise:** Implement list and create routes using in-memory data.

### Day 5 — DTOs and validation

- Define request DTOs and validate required fields and formats.
- Return clear errors and appropriate status codes.
- **Exercise:** Reject invalid records and add a test for invalid input.

### Day 6 — PostgreSQL and data modeling

- Learn tables, columns, primary keys, foreign keys, and simple queries.
- Add a migration and connect through the ORM or data library selected by the team.
- **Exercise:** Persist and retrieve learning records locally.

### Day 7 — Relationships and query behavior

- Add one related concept such as tags, learner, or progress updates.
- Learn filtering, sorting, pagination basics, and transaction purpose.
- **Exercise:** Add a filtered list endpoint and explain the query.

### Day 8 — Authentication and security basics

- Learn authentication versus authorization and how protected routes work.
- Validate on the server, avoid logging secrets, and use least-privilege access.
- **Exercise:** Protect one route using the approved training approach; do not invent a home-grown password system.

### Day 9 — Testing and API documentation

- Write unit tests for business rules and integration tests for routes.
- Document request examples, response shapes, and error cases.
- **Exercise:** Test successful creation, invalid input, missing record, and unauthorized access.

### Day 10 — Delivery and demo

- Review configuration, migrations, logs, and error handling.
- Document local setup and make a production build.
- **Exercise:** Demo the API with an HTTP client and explain one security decision.

## Completion checklist

- [ ] API supports list, detail, create, and update operations.
- [ ] Data is stored in PostgreSQL with a documented schema or migration.
- [ ] Invalid input receives a clear error response.
- [ ] Protected behavior uses the team's approved authentication approach.
- [ ] Tests cover business rules and key API responses.
- [ ] README explains setup, configuration, and example requests without secrets.
- [ ] The learner can explain the request flow from controller to service to database.

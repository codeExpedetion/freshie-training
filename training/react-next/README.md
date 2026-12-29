# Frontend Training: React + Next.js

A 10-day introduction to building browser interfaces. Work through the days in order. Each day should end with a small working change in the same practice app: a simple learning catalog.

## Goals

By the end, you should be able to build a responsive multi-page interface, describe how data moves through React components, handle form and loading states, and make basic accessibility checks.

## Suggested setup

Use the Node.js version and package manager selected by your mentor. Create a practice app using the current official Next.js setup instructions. Keep dependencies current through the project scaffold and team guidance rather than copying stale version numbers from a training note.

References: [MDN HTML](https://developer.mozilla.org/en-US/docs/Learn/HTML), [MDN CSS](https://developer.mozilla.org/en-US/docs/Learn/CSS), [JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide), [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html), [React Learn](https://react.dev/learn), [Next.js Learn](https://nextjs.org/learn).

## Ten-day plan

### Day 1 — How a web page works

- Learn browser, server, URL, HTML, CSS, and JavaScript roles.
- Inspect a page with browser developer tools.
- Make a small page with a title, sections, links, and a list.
- **Exercise:** Write a semantic HTML page for a fictional course.

### Day 2 — HTML forms and accessibility basics

- Use headings in order, landmarks, labels, buttons, and useful link text.
- Learn why semantic elements help keyboard and assistive technology users.
- **Exercise:** Add a labeled course search form and navigate it using only the keyboard.

### Day 3 — CSS layout

- Learn selectors, cascade, box model, spacing, typography, Flexbox, and Grid.
- Use responsive layout techniques rather than fixed page widths.
- **Exercise:** Style the course list for a narrow and wide screen.

### Day 4 — JavaScript fundamentals

- Practice values, arrays, objects, conditions, loops, and functions.
- Use browser events to respond to a search field.
- **Exercise:** Filter sample courses by title and category.

### Day 5 — TypeScript fundamentals

- Add types for course data and function inputs/outputs.
- Practice optional values, unions, and narrowing.
- Learn to read a useful compiler error.
- **Exercise:** Type the course list and show a no-results message.

### Day 6 — React components and props

- Break a page into components; pass data with props.
- Render a list with stable keys and keep components focused.
- **Exercise:** Build `CourseCard`, `CourseList`, and a page heading from sample data.

### Day 7 — State and forms

- Use state for user interaction and controlled inputs for forms.
- Avoid storing values that can be calculated from existing state.
- **Exercise:** Add a category filter and an add-course form with required-field feedback.

### Day 8 — Next.js routes and data loading

- Learn the project structure, layouts, route segments, and navigation.
- Understand at a beginner level when a component needs browser-side interaction.
- **Exercise:** Create a catalog route and a course detail route.

### Day 9 — UI states and testing

- Handle loading, empty, success, and failure states.
- Practice accessible names, visible focus, heading structure, and responsive checks.
- Write a component test for a user-visible behavior, using the team's chosen test tools.
- **Exercise:** Add and test a not-found or empty state.

### Day 10 — Finish and present

- Review the app for naming, duplicate logic, and keyboard use.
- Write setup and usage instructions in README.
- Make a production build and fix issues found by the build.
- **Exercise:** Demo the catalog and explain one component and one design decision.

## Completion checklist

- [ ] The app has a responsive catalog and detail page.
- [ ] Search or filter behavior works with typed data.
- [ ] A form shows useful validation feedback.
- [ ] Empty and not-found states are handled.
- [ ] Main flows work by keyboard and controls have clear labels.
- [ ] README explains how to install and run the app.
- [ ] The learner can explain props, state, and the route structure.

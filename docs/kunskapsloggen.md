## Summary

## Week 38 – The framework and the way of working

### What I have understood

Fullstack 4: In Vue you build the interface from components that each have their own template and logic.
You describe what should be shown based on data, and when the data changes Vue updates the page for you.
This matters when many parts of the page depend on the same data, since you avoid changing the DOM by hand.

### Where it shows in my work

Fullstack 4: the login view and the Pinia store in [PR #43](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/43), and the move of the guide, tour and profile views to Vue (commit 932e0ff).

## Week 39 – Routing, state and CI

### What I have understood

Fullstack 5: The router switches view based on the address without the whole page being fetched from the server again.
State that several components need, for example who is logged in, is put in a store (Pinia) so that they all read the same value.
A route guard can send a logged-out user to the login, but the real protection has to be in the API.

Cloud 3: CI means that the code is checked automatically on every pull request and on every push to main.
Our pipeline runs, among other things, typecheck, lint, format check, tests and build.
Errors are then found before they end up in main, instead of depending on someone remembering to run the checks locally.

### Where it shows in my work

Fullstack 5: my session store in [PR #43](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/43) and the routes in `client/src/router/index.js`.
The store has since been replaced by `stores/auth.ts`, and the current route guard was written by a teammate.
Cloud 3: the typecheck step in [PR #18](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/18), `.github/workflows/ci.yml`.

## Week 40 – TypeScript and quality assurance

### What I have understood

Fullstack 3: TypeScript adds types that are checked before the code runs.
With shared types for the API, it is noticed immediately if the client uses a field that does not exist.
The types disappear when the code runs, so input from outside still has to be validated.

Cloud 5 and 6: Quality assurance consists of several layers that catch different errors.
Typecheck finds type errors, lint and format keep the code consistent, and tests show that the behaviour is correct.
They are most useful when they run automatically in the pipeline.

### Where it shows in my work

Fullstack 3: `shared/src/types.ts` and the typecheck step in [PR #18](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/18).
Cloud 5 and 6: typecheck in the pipeline ([PR #18](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/18)) and tests for the session store and the login view ([PR #43](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/43)).

## Week 41 – NoSQL and containers

### What I have understood

In a document database you store what is read together in the same document, here a tour with its measurement points.
Fewer lookups are then needed, but copied data can become outdated and has to be updated.
Data shared by many, such as users and guides, stays in Postgres in our case.

Cloud 4: A container packages the app together with what it needs, so that it runs the same way locally, in CI and in the cloud.
An image is the template and the container is the running instance.
With Compose you start several services together.

## Week 42 – GraphQL

### What I have understood

Fullstack 2: With GraphQL the client chooses which fields it wants, through a schema and a single endpoint.
It pays off when a view needs a small part of a lot of data.
Resolvers can cause N+1 queries against the database, and this is solved with DataLoader, which batches the lookups.

### Where it shows in my work

Fullstack 2: DataLoader in [PR #97](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/97) (the tour list went from 138 to 4 database queries, see `docs/testing.md`).

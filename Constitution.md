A multiplayer “Bullshit Bingo” game for meetings, where coworkers simultaneously mark corporate buzzwords as they appear.
The Application is written in `Python` and uses `Django` as the backend framework.
The frontend is build with `HTMX`.
The documentation is built with `MyST` and `Sphinx`.
When a task requires refactoring of existing code, do the refactor first in a dedicated step.
We use TDD strictly: Tests written → User approved → Tests fail → Then implement; Red-Green-Refactor cycle strictly enforced. 
All features must be covered with test.
The backend uses pytest as the testing framework, the frontend is tested with playwright.
Use property based testing with `hypothesis` for the backend and `fast-check` for the frontend.
Do not introduce any other JavaScript frameworks or libraries, if custom code has to be written for the frontend it must be written with TypeScript and have 100% test coverage. 
We prefer functional programming patterns.
View logic, business logic, and database access MUST be strictly separated.
Modules should be small and serve a single purpose.
Documentation is a first class citizen. All functions have to be documented with a docstring. Do NOT document what the function does, DO document why and when to use the function. They get included with `sphinx.ext.autodoc` in the documentation.
Add user facing documentation and developer documentation to the sphinx docs. Always check that the documentation is up-to-date and not outdated.

The Application is written in Python and uses Django as the backend.
The frontend is build with HTMX.
We use TDD strictly. 
All features must be covered with test.
The backend uses pytest as the testing framework, the frontend is tested with playwright.
Use property based testing with `hypothesis` for the backend and `fast-check` for the frontend.
Do not introduce any other JavaScript frameworks or libraries, if custom code has to be written for the frontend it must be written with TypeScript and have 100% test coverage. 
We prefer functional programming patterns.
View logic, business logic, and database access MUST be strictly separated.
Modules should be small and serve a single purpose.

#### Query Builder
We faced many problems in handling queries. We have a lot of queries and also we tried reusing a  few queries, but failed. A flexible query builder can help us with this problem. We are planning to use knex js as a query builder.

#### Refactor and remove duplications in frontend code
We have a few duplications in pug, css and js files. And also need some js refactoring.

#### Use pug for rendering dashboard stories
Everywhere in our app, we rendering our stories using pug itself. But in dashboard, we are not rendering using pug. So we want to move that to pug.

#### Fix inconsistency in tests
We didn’t prioritise reviewing our tests. So there are a few inconsistencies in tests. Adding more tests without fixing the existing inconsistencies will be hard going forward. So we need to fix the inconsistencies.

#### Separate router for authenticated user
Currently, we have a privateRoutes array and a middleware that will check authentication of the user and allow access to privateRoutes. We want to use a separate router instead of a privateRoutes.

#### Mock DB client in handlers tests
We were directly hitting the DB in handlers tests. We realised that mocking the db will be far better to check for logic while testing handlers.
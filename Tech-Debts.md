#### Query Builder
We faced many problems in handling queries. We have a lot of queries and also we tried reusing a  few queries, but failed. A flexible query builder can help us with this problem. We are planning to use knex js as a query builder.

#### DB Migration
As of now, we are using sqlite3 as our DB. But, in order to host our app, we definitely need to move to other server based DB. We are planning to migrate our DB to postgresql. And the query builder knex supports postgres. So it would be easy to migrate to postgres after moving our queries to knex.

#### Storing images in cloud
We are storing all the cover images in our local filesystem. We want to move our image storage to some cloud based storage. So we planned to use Cloudinary or Dropbox to store our images.

#### Frontend code review
We have a few duplications in pug, css and js files. And also need some js refactoring.

#### Use pug for rendering dashboard stories
Everywhere in our app, we rendering our stories using pug itself. But in dashboard, we are not rendering using pug. So we want to move that to pug.

#### Reviewing tests
We didn’t prioritize reviewing our tests. So we also need to review our tests.

#### Separate router for authenticated user
Currently, we have a privateRoutes array and a middleware that will check authentication of the user and allow access to privateRoutes. We want to use a separate router instead of a privateRoutes.

#### Image type validation
We need to verify whether the uploaded file is an image or not in our server

#### Mock DB client in handlers tests

#### Rename the field image_name to image_url in published_stories table

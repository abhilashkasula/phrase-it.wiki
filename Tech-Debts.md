#### Query Builder
We faced many problems in handling queries. We have a lot of queries and also we tried reusing a  few queries, but failed. A flexible query builder can help us with this problem. We are planning to use knex js as a query builder.

#### DB Migration
As of now, we are using sqlite3 as our DB. But, in order to host our app, we definitely need to move to other server based DB. We are planning to migrate our DB to postgresql. And the query builder knex supports postgres. So it would be easy to migrate to postgres after moving our queries to knex.

#### Storing images in cloud
We are storing all the cover images in our local filesystem. We want to move our image storage to some cloud based storage. So we planned to use Cloudinary or Dropbox to store our images.

#### Frontend code review
Until now we mostly concentrated on backend code in all our reviews and a little bit of frontend code. So we also need to review thoroughly our frontend code. (including css, js and pug files)

#### Use pug for rendering dashboard stories
Everywhere in our app, we rendering our stories using pug itself. But in dashboard, we are not rendering using pug. So we want to move that to pug.

#### Decoupling github user details
Currently  we are using github username to show in our app. Instead of using github user details, we want to give users an ability to provide user details. For that we should have two separate flows for login and signup.

#### Reviewing our tests
We didn’t prioritize reviewing our tests. So we also need to review our tests.

#### Separate router for authenticated user
Currently, we have a privateRoutes array and a middleware that will check authentication of the user and allow access to privateRoutes. We want to use a separate router instead of a privateRoutes.

#### Modify 'hasFields' middleware to check for datatype
We have a middleware hasFields that check whether required fields are present or not for a post request. So, there is a chance that user can give other datatype like strings for id. So we thought of modifying our middleware 'hasFields' to check for types also

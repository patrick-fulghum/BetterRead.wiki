FrontEnd Routes

/ displays homepage

/user/sign_in displays sign in page

/user/show/:id displays user profile page

/user/show redirects to /

/user redirects to /

/book redirects to book discovery page

/book/show/:id displays book profile page

/review/list/:id particular person's particular bookshelf

BackEnd Routes

books: 

  GET: api/books/:id (show)

  GET: api/books (index)

  POST: api/books (create)

  PATCH: api/books/:id (update)

  DELETE: api/books/:id (destroy)

users:

  GET: api/users/:id (show)

  POST: api/users (create)

  PATCH: api/users/:id (update)

  DELETE: api/users/:id (destroy)

reviews: (This is nested in the books)

  GET: api/books/:id/review/:id (show)

  POST: api/books/:id/review (create)

  PATCH: api/books/:id/review/:id (update)

  GET: api/books/:id/review (index)

  DELETE: api/books/:id/review/:id (destroy)
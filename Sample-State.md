{

  entities: {

    books: {

      1: {

        id: 1,

        title: At The Mountains of Madness

        description: An expedition to Antarctica has disastrously consequences.

        price: 10

        rating: 5

        genre: horror

        author_id: 1

        ISBN: "9781519267825"

        cover_image_url: http://cdn.collider.com/wp-content/uploads/at-the-mountains-of-madness-book-cover.jpg

      },

    },

    users: {

      1: {

        id: 1

        email_address: helloworld@domain.url

        bookshelves: [1]

      }

    }

    bookshelves: {

      1: {

        id: 1

        books: []

        name: to-read

      }

    }

  },

  ui: {

    dropdowns: [browse, community],

    forms: [newBook, importBook],

  },

  session: {

    id: integer,

    email-address: string,

  },

  errors: {

    login: [Sorry, we didn’t recognize that email/password combination. Please try again.]
    login: [Please include an @ in the email address]
    book: [A book already exists by that name.]
    bookshelf: [Shelf couldn't be created. Shelf name is either invalid or duplicated.]
  }

}

Users:

id:int, username:str, password_digest:str, session_token:str, profile_image_url:str

Books:

id:int, title:str, description:str, price:int, rating:int, genre:str, author_id:int, ISBN:str, cover_image_url:str

Follows:

id:int, user_id:int, author_id:int

Authors:

id:int, name:str, website:str, genre:str, influences:str, brief:str, profile_image_url:str

Bookshelves:

name:string, feature:boolean, sortable:boolean, sticky:boolean, exclusive:boolean, recs:boolean owner_id:int

Reviews:

id:int, book_id:int, reviewer_id:int, title:string body:string
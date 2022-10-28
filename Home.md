Welcome to the cmput404-Group-Project wiki!

# API DOCUMENTATION

## HOST 
localhost:8000

## CORS WHITELIST
localhost:3000 (react front end application)

## AUTHORS
method types: GET
URL: : backendapi/authors/



## AUTHOR
method types: GET and POST
URL: :'backendapi/authors/<author_id>'

GET : retrieve AUTHOR_ID’s profile
POST: update AUTHOR_ID’s profile



## LOGIN
url : backendapi/auth/login

## REGISTER
url : backendapi/auth/register


## POST
methods: GET , POST, DELETE, PUT
url : backendapi/authors/<author_id>/posts/<post_id>

GET: get the public post whose id is post_id
POST: update the post whose id is post_id(must be authenticated)
DELETE: remove the post whose id is post_id
PUT: create a post where its id is post_id





## LIKES

url : 'backendapi/authors/<author_id>/inbox'
POST : send a like object to author_id

url : backendapi/authors/<author_id>/posts/<post_id>/likes
GET : a list of likes from other authors on author_id post post_id

url : 'backendapi/authors/<author_id>/posts/<post_id>/comments/<comment_id>/likes
GET: a list of likes from other authors on author_id's post post_id comment comment_id



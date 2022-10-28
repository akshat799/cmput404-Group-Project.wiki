Welcome to the cmput404-Group-Project wiki!

# API DOCUMENTATION

## HOST 
localhost:8000

## CORS WHITELIST
localhost:3000 (react front end application)

## AUTHORS
method types: GET <br/>
URL: : backendapi/authors/



## AUTHOR
method types: GET and POST <br/>
URL: :'backendapi/authors/<author_id>' <br/>

GET : retrieve AUTHOR_ID’s profile <br/>
POST: update AUTHOR_ID’s profile<br/>



## LOGIN
url : backendapi/auth/login

## REGISTER
url : backendapi/auth/register


## POST
methods: GET , POST, DELETE, PUT<br/>
url : backendapi/authors/<author_id>/posts/<post_id><br/>

GET: get the public post whose id is post_id<br/>
POST: update the post whose id is post_id(must be authenticated)<br/>
DELETE: remove the post whose id is post_id<br/>
PUT: create a post where its id is post_id<br/>





## LIKES

url : 'backendapi/authors/<author_id>/inbox'<br/>
POST : send a like object to author_id<br/>

url : backendapi/authors/<author_id>/posts/<post_id>/likes<br/>
GET : a list of likes from other authors on author_id post post_id<br/>

url : 'backendapi/authors/<author_id>/posts/<post_id>/comments/<comment_id>/likes<br/>
GET: a list of likes from other authors on author_id's post post_id comment comment_id<br/>



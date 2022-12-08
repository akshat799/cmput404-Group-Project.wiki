Welcome to the cmput404-Group-Project wiki!

# API Reference

#### Library needed

```
  pip -install -r requirements.txt
```
## Host

Backend : https://cmput404team18-backend.herokuapp.com

## Node Credentials
Node credentials with Basic Authentication need to be actived by admin before connection

Username:t18user1

Password:Password123!

host: https://www.exampleEndpoint.com/service

## Authentication (local)

**POST** URL: /backendapi/auth/register/


  Register an now user, sample schema:
```

                    Eg. {
                        # the user name of the author(required)
                        "username":"Lara Croft",
                        # the password the author(required, min length 8)
                        "password":"abcd1234",
                        # the display name of the author(required)
                        "displayName":"Lara Croft",
                        # the email address of the author(required)
                        "email":"Lara@gmail.com",
                        # the github name of the author(optional)
                        "githubName":"LaraCroft"
                        }

```
Register an now user, a JWT token will be return this is use for local Authizaion sample Response:

                    Eg. {
                        "user":{
                             "id": "745f172c-1a65-41c1-af4e-72bfb47a3f91",
                             "username": "Lara Croft",
                             "displayName": "Lara Croft",
                             "url": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/745f172c-1a65-41c1-af4e-72bfb47a3f91",
                             "profileImage": "https://cdn.pixabay.com/photo/2017/07/18/23/23/user-2517433_1280.png",
                             "is_active": true,
                             "created": "2022-12-03T04:43:59.693624Z",
                             "email": "Lara@gmail.com"`
                        },
                        "refresh": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTY3MTc3MDYzOSwiaWF0IjoxNjcwMDQyNjM5LCJqdGkiOiIyMjk5YzYwZDYxN2I0ZWJmYWRhYzE0ZDA0NDYwNjkzMSIsInVzZXJfaWQiOiI3NDVmMTcyYy0xYTY1LTQxYzEtYWY0ZS03MmJmYjQ3YTNmOTEifQ.zuprVvaIscjhHEJARDfiJ0jeeZW19l3POGjTj43DYvM",
                         "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjcxNzcwNjM5LCJpYXQiOjE2NzAwNDI2MzksImp0aSI6ImRhZGMxODc1ZWQ4NDRhN2RiNmM1ODc0NmFlY2U0NTM1IiwidXNlcl9pZCI6Ijc0NWYxNzJjLTFhNjUtNDFjMS1hZjRlLTcyYmZiNDdhM2Y5MSJ9.K4sYasaZYAjVmUnHdBVFPsHQlUrP5pTBb4NKiZmqcvA"
                         }

**POST** URL: /backendapi/auth/login/


  login an current user a JTTW token will also reponse after login, sample schema:
```

                    Eg. {
                        # the user name of the author(required)
                        "username":"Lara Croft",
                        # the password the author(required, min length 8)
                        "password":"abcd1234",
                        }

```


## Authors

**GET** URL: /backendapi/authors

To get all authors list.
```authors
  
```

## Single Author

**GET** URL: /backendapi/authors/{author_id}

To get the author {author_uuid}’s profile details.
```author
  
```

**POST** URL: /backendapi/authors/{author_id}

Update the author’s profile details.
```
  

                    Eg. {
                        # the display name of the author
                        "displayName":"Lara Croft",
                        # url to the authors profile
                        "url":"https://cmput404team18-backend.herokuapp.com/backendapi/authors/745f172c-1a65-41c1-af4e-72bfb47a3f91",
                        # HATEOS url for Github API
                        "github": "http://github.com/LaraCroft",
                        # Image from a public domain
                        "profileImage": "https://cdn.pixabay.com/photo/2017/07/18/23/23/user-2517433_1280.png"
                        }

```

## Posts

**GET** URL: /backendapi/authors/posts/

To get all public posts that are listed.
```posts
  
```
**GET** URL: /backendapi/authors/{author_id}/posts/

To get all posts of the author {author_id}.
```posts
  
```

**POST** URL: /backendapi/authors/{author_id}/posts/

To create a new post, with a new UUID, sample schema:
```
  

                            Eg.    {
                                        "title": "Sample Team 18 Post",
                                        "description": "sample post",
                                        "content": "this is a sample conent",
                                        "categories": ["web","tutorial"],
                                        "contentType": "text/plain",
                                        "visibility": "PUBLIC",
                                        "unlisted": false,
                                    }

```

**GET** URL: /backendapi/authors/{author_id}/posts/{post_id}

GET get the public post whose id is {post_id}
```posts
  
```

**POST** URL: /backendapi/authors/{author_id}/posts/{post_id}

update the post whose id is {post_id} (must be authenticated)
```posts
  
```

**DELETE** URL: /backendapi/authors/{author_id}/posts/{post_id}

remove the post whose id is {post_id}
```posts
  
```

**PUT** URL: //service/authors/{author_id}/posts/{post_id}

edit a post where its id is {post_id}
```
  
```


## Image Posts(Not implement yet)

**GET** URL: //backend/authors/{author_id}/posts/{post_id}/image

To get image of a post {post_id}. If no image file associate with, return 404. If so, display the image
```
```

## Comments

**GET** URL: /backendapi/authors/{author_id}/posts/{post_id}/comments

To get comments of a post {post_id}.
```

 Eg.     {
            "type":"comments",
            "page": 1,
            "size": 1,
            "post": "a8a6e50b-4073-4a61-87f8-0da8c5e0ff03",
            "id": "a8a6e50b-4073-4a61-87f8-0da8c5e0ff03/comments",
            "comments":[
                {
                  "id": "c1fb7233-9036-463d-9f95-45af70a72aeb",
                  "url_id": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/b947d4f2-6dfe-4a47-a4c8-0b1dca28cce9/posts/a8a6e50b-4073-4a61-87f8-0da8c5e0ff03/comments/c1fb7233-9036-463d-9f95-45af70a72aeb",
                  "comment": "Old english is hard",
                  "contentType": "text/plain",
                  "published": "2022-12-01T20:54:28.374880Z",
                  "updated": "2022-12-01T20:54:28.375161Z",
                  "post": "a8a6e50b-4073-4a61-87f8-0da8c5e0ff03",
                  "author": "38ad7de4-543c-422d-9a68-16fd32e1d9f7"
               } 
             ]
          }

```

**POST** URL: /backendapi/authors/{author_id}/posts/{post_id}/comments

To create comments of a post {post_id}.
```
  
                          Eg. {
                                        "type": "comment",
                                        "comment": "comment content",
                                        "contentType":"text/plain"
                                    }
```

## Likes

**GET** URL: /backendapi/authors/{author_id}/posts/{post_id}/likes

To get list of object of a post {post_id}
```
  
  
   Eg.     {
            "type":"likes",
            "items":[
                        {
                        "@context": "https://www.w3.org/ns/activitystreams",
                        "summary": "Lara Croft Likes your post",         
                        "type": "Like",
                        "author":{
                            "type":"author",
                            "id":"http://127.0.0.1:5454/authors/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
                            "host":"http://127.0.0.1:5454/",
                            "displayName":"Lara Croft",
                            "url":"http://127.0.0.1:5454/authors/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
                            "github":"http://github.com/laracroft",
                            "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
                        },
                        "object":"http://127.0.0.1:5454/authors/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/764efa883dda1e11db47671c4a3bbd9e"
                        }
                    ]
          }
```

## Liked

**GET** URL: /backendapi/authors/{author_id}/liked

To get list of object of a author{author_id} liked
```
  
  
  Eg.     {
            "type":"liked",
            "items":[
                        {
                        "@context": "https://www.w3.org/ns/activitystreams",
                        "summary": "Lara Croft Likes your post",         
                        "type": "Like",
                        "author":{
                            "type":"author",
                            "id":"http://127.0.0.1:5454/authors/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
                            "host":"http://127.0.0.1:5454/",
                            "displayName":"Lara Croft",
                            "url":"http://127.0.0.1:5454/authors/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
                            "github":"http://github.com/laracroft",
                            "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
                        },
                        "object":"http://127.0.0.1:5454/authors/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/764efa883dda1e11db47671c4a3bbd9e"
                        }
                    ]
          }
```
## Inbox

**GET** URL: /backendapi/authors/{author_id}/inbox

To get list of objects that send to a author's inbox
```
  
{
    "type": "inbox",
    "author": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/b947d4f2-6dfe-4a47-a4c8-0b1dca28cce9",
    "items": [
        {
            "id": "bf049da5-009b-43b7-b453-a2319773764b",
            "type": "comment",
            "author": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/38ad7de4-543c-422d-9a68-16fd32e1d9f7",
            "url_id": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/b947d4f2-6dfe-4a47-a4c8-0b1dca28cce9/posts/7b23f5b4-1460-438d-96f4-237ff4ce4ad1/comments/bf049da5-009b-43b7-b453-a2319773764b",
            "comment": "New comments for inbox create test",
            "published": "2022-12-02T05:50:35.524268Z",
            "contentType": "text/plain"
        }
    ]
}
```
**POST** URL: /backendapi/authors/{author_id}/inbox

send friend request to inbox
```
{
    "type":"follow",
    "object":"http://127.0.0.1:5454/authors/9de17f29c12e8f97bcbbd34cc908f1baba40658e"
}
   
```
**POST** URL: /backendapi/authors/{author_id}/inbox/like

send post like or comment like
```
{
    "at_context":"https://www.w3.org/ns/activitystreams",
    "summary" : "Lara Croft Likes your post",
    "author":"38ad7de4-543c-422d-9a68-16fd32e1d9f7",
    "post":"7ca78c1f-4cda-4631-9401-0b37cfb2b23a",
    "object":"/authors/38ad7de4-543c-422d-9a68-16fd32e1d9f7/posts/7ca78c1f-4cda-4631-9401-0b37cfb2b23a"
}
   
```

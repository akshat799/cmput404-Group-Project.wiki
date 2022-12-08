Welcome to the cmput404-Group-Project wiki!

# API Reference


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

To get all authors list. Example Response:
```authors
{
    "type": "authors",
    "items": [
        {
            "type": "author",
            "id": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/f6d3488a-5445-4ffb-8d87-57d2a8cf126d",
            "url": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/f6d3488a-5445-4ffb-8d87-57d2a8cf126d",
            "host": "https://cmput404team18-backend.herokuapp.com/backendapi/",
            "displayName": "Akshat",
            "profileImage": "https://cdn.pixabay.com/photo/2017/07/18/23/23/user-2517433_1280.png",
            "created": "2022-11-30T10:45:58.452020Z",
            "is_active": true,
            "email": "gulati.akshat799@gmail.com",
            "github": "http://github.com/akshat799"
        },
        {
            "type": "author",
            "id": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/d76f5a7c-ebed-4f91-8452-e86e76e46195",
            "url": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/d76f5a7c-ebed-4f91-8452-e86e76e46195",
            "host": "https://cmput404team18-backend.herokuapp.com/backendapi/",
            "displayName": "Test User",
            "profileImage": "https://cdn.pixabay.com/photo/2017/07/18/23/23/user-2517433_1280.png",
            "created": "2022-12-01T09:57:56.880810Z",
            "is_active": true,
            "email": "test@testing.com",
            "github": "http://github.com/tst"
        },
       ]
}
```

## Single Author

**GET** URL: /backendapi/authors/{author_id}

To get the author {author_uuid}’s profile details. Example Response:
```author
{
    "type": "author",
    "id": "d76f5a7c-ebed-4f91-8452-e86e76e46195",
    "url": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/d76f5a7c-ebed-4f91-8452-e86e76e46195",
    "host": "https://cmput404team18-backend.herokuapp.com/backendapi/",
    "displayName": "Test User",
    "profileImage": "https://cdn.pixabay.com/photo/2017/07/18/23/23/user-2517433_1280.png",
    "created": "2022-12-01T09:57:56.880810Z",
    "is_active": true,
    "email": "test@testing.com",
    "githubName": "tst"
}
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

To get all public posts that are listed. Example Response:
```posts
{
    "type": "posts",
    "items": [
        {
            "id": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/7e7f41b8-617c-4433-9bb2-cb21723007ce/posts/a93af985-cbd8-4166-aff0-5b62f1ff873b",
            "type": "post",
            "title": "hi this is testing",
            "source": "https://cmput404team18-backend.herokuapp.com/",
            "origin": "https://cmput404team18-backend.herokuapp.com/",
            "description": "akshat",
            "contentType": "text/html",
            "content": "<h1>hello</h1>",
            "categories": [
                "web"
            ],
            "count": 1,
            "comments": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/7e7f41b8-617c-4433-9bb2-cb21723007ce/posts/a93af985-cbd8-4166-aff0-5b62f1ff873b/comments",
            "size": 0,
            "published": "2022-12-08T01:59:41.212074Z",
            "visibility": "PUBLIC",
            "unlisted": false,
            "author": {
                "type": "author",
                "id": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/7e7f41b8-617c-4433-9bb2-cb21723007ce",
                "host": "https://cmput404team18-backend.herokuapp.com/backendapi/",
                "displayName": "akshatgulati",
                "url": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/7e7f41b8-617c-4433-9bb2-cb21723007ce",
                "github": "http://github.com/akshat799",
                "profileImage": "https://cdn.pixabay.com/photo/2017/07/18/23/23/user-2517433_1280.png"
            }
        },
        {
            "id": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/b947d4f2-6dfe-4a47-a4c8-0b1dca28cce9/posts/a11e0169-3a5c-4aa1-9baa-db7b8c7beabc",
            "type": "post",
            "title": "HI",
            "source": "https://cmput404team18-backend.herokuapp.com/",
            "origin": "https://cmput404team18-backend.herokuapp.com/",
            "description": "Hello",
            "contentType": "text/markdown",
            "content": "Heyyyy",
            "categories": [],
            "count": 0,
            "comments": null,
            "size": 0,
            "published": "2022-12-08T00:19:26.015879Z",
            "visibility": "PUBLIC",
            "unlisted": false,
            "author": {
                "type": "author",
                "id": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/b947d4f2-6dfe-4a47-a4c8-0b1dca28cce9",
                "host": "https://cmput404team18-backend.herokuapp.com/backendapi/",
                "displayName": "testuser1",
                "url": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/b947d4f2-6dfe-4a47-a4c8-0b1dca28cce9",
                "github": "http://github.com/mygithub",
                "profileImage": "https://cdn.pixabay.com/photo/2017/07/18/23/23/user-2517433_1280.png"
            }
        },
       ]
} 
```
**GET** URL: /backendapi/authors/{author_id}/posts/

To get all posts of the author {author_id}.
```posts
[
    {
        "id": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/38ad7de4-543c-422d-9a68-16fd32e1d9f7/posts/48999746-bde9-4354-968c-875b4e35b38c",
        "type": "post",
        "title": "PLAIN Create POST TEST Jason",
        "source": "https://cmput404team18-backend.herokuapp.com/",
        "origin": "https://cmput404team18-backend.herokuapp.com/",
        "description": "sample post",
        "contentType": "text/plain",
        "content": "this is a sample test conent from Jason for create post test",
        "categories": [
            "web",
            "texttest"
        ],
        "count": 0,
        "comments": null,
        "size": 0,
        "published": "2022-12-03T23:01:48.266877Z",
        "visibility": "PUBLIC",
        "unlisted": true,
        "author": {
            "type": "author",
            "id": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/38ad7de4-543c-422d-9a68-16fd32e1d9f7",
            "host": "https://cmput404team18-backend.herokuapp.com/backendapi/",
            "displayName": "JasonChen66",
            "url": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/38ad7de4-543c-422d-9a68-16fd32e1d9f7",
            "github": "http://github.com/jasonchen66",
            "profileImage": "https://cdn.pixabay.com/photo/2017/07/18/23/23/user-2517433_1280.png"
        }
    },
    {
        "id": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/38ad7de4-543c-422d-9a68-16fd32e1d9f7/posts/51346f14-0aae-4b72-b4f8-93ceb04b7f8f",
        "type": "post",
        "title": "PLAIN POST TEST Jason",
        "source": "https://cmput404team18-backend.herokuapp.com/",
        "origin": "https://cmput404team18-backend.herokuapp.com/",
        "description": "sample post",
        "contentType": "text/plain",
        "content": "this is a sample test conent from Jason for html conent type",
        "categories": [
            "web",
            "texttest"
        ],
        "count": 3,
        "comments": "https://cmput404team18-backend.herokuapp.com/",
        "size": 0,
        "published": "2022-12-03T22:44:27Z",
        "visibility": "FRIENDS",
        "unlisted": true,
        "author": {
            "type": "author",
            "id": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/38ad7de4-543c-422d-9a68-16fd32e1d9f7",
            "host": "https://cmput404team18-backend.herokuapp.com/backendapi/",
            "displayName": "JasonChen66",
            "url": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/38ad7de4-543c-422d-9a68-16fd32e1d9f7",
            "github": "http://github.com/jasonchen66",
            "profileImage": "https://cdn.pixabay.com/photo/2017/07/18/23/23/user-2517433_1280.png"
        }
    },
]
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

GET get the public post whose id is {post_id}. Example Response:
```posts
{
    "id": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/38ad7de4-543c-422d-9a68-16fd32e1d9f7/posts/48999746-bde9-4354-968c-875b4e35b38c",
    "type": "post",
    "title": "PLAIN Create POST TEST Jason",
    "source": "https://cmput404team18-backend.herokuapp.com/",
    "origin": "https://cmput404team18-backend.herokuapp.com/",
    "description": "sample post",
    "contentType": "text/plain",
    "content": "this is a sample test conent from Jason for create post test",
    "categories": [
        "web",
        "texttest"
    ],
    "count": 0,
    "comments": null,
    "size": 0,
    "published": "2022-12-03T23:01:48.266877Z",
    "visibility": "PUBLIC",
    "unlisted": true,
    "author": {
        "type": "author",
        "id": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/38ad7de4-543c-422d-9a68-16fd32e1d9f7",
        "host": "https://cmput404team18-backend.herokuapp.com/backendapi/",
        "displayName": "JasonChen66",
        "url": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/38ad7de4-543c-422d-9a68-16fd32e1d9f7",
        "github": "http://github.com/jasonchen66",
        "profileImage": "https://cdn.pixabay.com/photo/2017/07/18/23/23/user-2517433_1280.png"
    }
} 
```

**POST** URL: /backendapi/authors/{author_id}/posts/{post_id}

update the post whose id is {post_id} (must be authenticated). Example Schema:
```posts
                             Eg.    {
                                        "title": "Update Team 18 Post",
                                        "description": "update post",
                                        "content": "this is a update conent",
                                        "categories": ["web","tutorial"],
                                        "contentType": "text/plain",
                                        "visibility": "PUBLIC",
                                        "unlisted": false,
                                    }
```

**DELETE** URL: /backendapi/authors/{author_id}/posts/{post_id}

remove the post whose id is {post_id}. Example Response:
```posts
 {
    "message": "Deletion successful"
}
```

**PUT** URL: //service/authors/{author_id}/posts/{post_id}

create a new post base on {post_id}. Example Schema:
```
                               Eg.    {
                                        "title": "Put Team 18 Post",
                                        "description": "put post",
                                        "content": "this is a put conent",
                                        "categories": ["web","tutorial"],
                                        "contentType": "text/plain",
                                        "visibility": "PUBLIC",
                                        "unlisted": false,
                                    }
```


## Image Posts

Image posts can be get and post as normal post which contains image information on content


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
## Followers

**GET** URL: backendapi/authors/{author_id}/followers

To get all the followers that are following this author. Example Response:
```
{
    "type": "followers",
    "items": [
        {
            "type": "author",
            "id": "3a1173ee-0c8b-4643-963a-c9eba1381f35",
            "host": "https://cmput404team18-backend.herokuapp.com/backendapi/",
            "displayName": "shubham",
            "url": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/3a1173ee-0c8b-4643-963a-c9eba1381f35",
            "github": "http://github.com/shubham",
            "profileImage": "https://cdn.pixabay.com/photo/2017/07/18/23/23/user-2517433_1280.png",
            "isTrueFriend": false
        }
    ]
}
```
**PUT** URL: backendapi/authors/{author_id}/followers/{foreign_author_id}

This is for accpect foreign author follow request. Example Response:
```
{
  "detail": "Following request has been accpected! Smaple Foreign Author is now following you! "
}
```
**DELETE** URL: backendapi/authors/{author_id}/followers/{foreign_author_id}

This is for foreign author unfollow request. Example Response:
```
 {"message":"Unfollow successful"}
```

## Likes

**GET** URL: /backendapi/authors/{author_id}/posts/{post_id}/likes

To get list of likes that this post recieved. Example Response:
```
[
    {
        "id": 183,
        "type": "like",
        "at_context": "wwww",
        "object": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/38ad7de4-543c-422d-9a68-16fd32e1d9f7/posts/4dc62984-4f8f-40df-ac6f-3b1b989404b8",
        "summary": "Jason like your post",
        "author": {
            "type": "author",
            "id": "b947d4f2-6dfe-4a47-a4c8-0b1dca28cce9",
            "host": "https://cmput404team18-backend.herokuapp.com/backendapi/",
            "displayName": "testuser1",
            "url": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/b947d4f2-6dfe-4a47-a4c8-0b1dca28cce9",
            "github": "http://github.com/mygithub",
            "profileImage": "https://cdn.pixabay.com/photo/2017/07/18/23/23/user-2517433_1280.png"
        },
        "post": "4dc62984-4f8f-40df-ac6f-3b1b989404b8",
        "comment": null
    },
]
```
**POST** URL: /backendapi/authors/{author_id}/inbox/like

send post like or comment like. Example Schema:
```
{
    "at_context":"https://www.w3.org/ns/activitystreams",
    "summary" : "Lara Croft Likes your post",
    "author":"38ad7de4-543c-422d-9a68-16fd32e1d9f7",
    "post":"7ca78c1f-4cda-4631-9401-0b37cfb2b23a",
    "object":"/authors/38ad7de4-543c-422d-9a68-16fd32e1d9f7/posts/7ca78c1f-4cda-4631-9401-0b37cfb2b23a"
}
   
```

## Liked

**GET** URL: /backendapi/authors/{author_id}/liked

To get list of object of a author{author_id} liked
```
{
    "type": "liked",
    "items": [
        {
            "id": 183,
            "type": "like",
            "at_context": "wwww",
            "object": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/38ad7de4-543c-422d-9a68-16fd32e1d9f7/posts/4dc62984-4f8f-40df-ac6f-3b1b989404b8",
            "summary": "Jason like your post",
            "author": {
                "type": "author",
                "id": "b947d4f2-6dfe-4a47-a4c8-0b1dca28cce9",
                "host": "https://cmput404team18-backend.herokuapp.com/backendapi/",
                "displayName": "testuser1",
                "url": "https://cmput404team18-backend.herokuapp.com/backendapi/authors/b947d4f2-6dfe-4a47-a4c8-0b1dca28cce9",
                "github": "http://github.com/mygithub",
                "profileImage": "https://cdn.pixabay.com/photo/2017/07/18/23/23/user-2517433_1280.png"
            },
            "post": "4dc62984-4f8f-40df-ac6f-3b1b989404b8",
            "comment": null
        },
    ]
}
```
## Inbox

**GET** URL: /backendapi/authors/{author_id}/inbox

To get list of objects that send to a author's inbox, for example comments, likes, posts. Example Response:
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


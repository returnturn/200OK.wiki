***
# **API List**
***
1. **[/service/posts](#posts)**
2. **[/service/posts/{str:post_id}](#single-post)**
    * **Notice: currently it only retrieve the public single post**
3. **[/service/posts/{str:post_id}/comments](#comments)**
    * **[Get commets of single post](#get-comments)**
    * **[Post commets of single post](#post-comments)**
4. **[/service/author/posts](#author_posts)**
5. **[/service/author/{str:author_id}/posts](#author_id_posts)**
6. **[/service/author/{str:author_id}](#author)**
7. **[/service/author/{str:author_id}/friends](#author_friends)**
8. **[/service/author/{str:author1_id}/friends/{str:author2_id}](#author_friendship)**
9. **[/service/friendrequest](#friendrequest)**
***

# **API Details**
* **<a id="posts"></a>[/service/posts](https://github.com/returnturn/200OK/wiki/API-List/#posts)**
    * **Description:** Get all public posts on our server using a node account.
    * **Method:** GET
    * **Example Body:** None
    * **Response:** A JSON file containing all public posts on our server. Post author information and comments on post included. Pagination not implemented.
    * **Example Response:** 
    ```
    {
        "query": "posts",
        "count": 1,
        "size": 20,
        "next": "not implemented",
        "previous": "not implemented",
        "posts": [
            {
                "title": "I need friends!!",
                "source": "",
                "origin": "http://127.0.0.1:5000//posts/6ca01532-cb23-4c9a-afde-6b5b3a8a2d06/",
                "description": "No description",
                "contentType": "text/plain",
                "content": "let's be friends!!!",
                "author": {
                    "id": "http://127.0.0.1:5000//author/43fffb25-b2e4-4980-a10b-dce847cfdc9a/",
                    "displayName": "Yipu1_5000",
                    "github": "",
                    "host": "http://127.0.0.1:5000/",
                    "url": "http://127.0.0.1:5000//author/43fffb25-b2e4-4980-a10b-dce847cfdc9a/"
                },
                "categories": [],
                "published": "2020-03-27T11:43:29.261371Z",
                "id": "6ca01532-cb23-4c9a-afde-6b5b3a8a2d06",
                "visibility": "PUBLIC",
                "unlisted": false,
                "count": 1,
                "size": 20,
                "previous": "Not implemented.",
                "next": "Not implemented.",
                "comments": [
                    {
                        "author": {
                            "id": "http://127.0.0.1:8000//author/d90eabf4-78ad-48dd-acb1-55e66470ddaf/",
                            "displayName": "Yipu1_coolest",
                            "github": "",
                            "host": "http://127.0.0.1:8000/",
                            "url": "http://127.0.0.1:8000//author/d90eabf4-78ad-48dd-acb1-55e66470ddaf/"
                        },
                        "comment": "ok",
                        "contentType": "text/plain",
                        "published": "2020-03-27T11:43:44.117874Z",
                        "id": "cee0f41d-c6f1-4dd9-869a-7fc59ca6887b"
                    }
                ],
                "visibleTo": []
            }
        ]
    }
    ```
    
* **<a id="single-post"></a>[/service/posts/{str:post_id}](https://github.com/returnturn/200OK/wiki/API-List/#single-post)**
    * **Description:** Get single public post on our server using a node account.
    * **Method:** GET
    * **Example Body:** None
    * **Response:** A JSON file containing single public posts on our server. Post author information and comments on post included.
    * **Example Response:** 
    ```
    {
        "query": "posts",
        "post": {
            "title": "I need friends!!",
            "source": "",
            "origin": "http://127.0.0.1:5000//posts/6ca01532-cb23-4c9a-afde-6b5b3a8a2d06/",
            "description": "No description",
            "contentType": "text/plain",
            "content": "let's be friends!!!",
            "author": {
                "id": "http://127.0.0.1:5000//author/43fffb25-b2e4-4980-a10b-dce847cfdc9a/",
                "displayName": "Yipu1_5000",
                "github": "",
                "host": "http://127.0.0.1:5000/",
                "url": "http://127.0.0.1:5000//author/43fffb25-b2e4-4980-a10b-dce847cfdc9a/"
            },
            "categories": [],
            "published": "2020-03-27T11:43:29.261371Z",
            "id": "6ca01532-cb23-4c9a-afde-6b5b3a8a2d06",
            "visibility": "PUBLIC",
            "unlisted": false,
            "count": 1,
            "size": 20,
            "previous": "Not implemented.",
            "next": "Not implemented.",
            "comments": [
                {
                    "author": {
                        "id": "http://127.0.0.1:8000//author/d90eabf4-78ad-48dd-acb1-55e66470ddaf/",
                        "displayName": "Yipu1_coolest",
                        "github": "",
                        "host": "http://127.0.0.1:8000/",
                        "url": "http://127.0.0.1:8000//author/d90eabf4-78ad-48dd-acb1-55e66470ddaf/"
                    },
                    "comment": "ok",
                    "contentType": "text/plain",
                    "published": "2020-03-27T11:43:44.117874Z",
                    "id": "cee0f41d-c6f1-4dd9-869a-7fc59ca6887b"
                }
            ],
            "visibleTo": []
        }
    }
    ```
    
* **<a id="comments"></a>[/service/posts/{str:post_id}/comments](https://github.com/returnturn/200OK/wiki/API-List/#comments)**
    * **<a id='get-comments'></a>[Get commets of single post](https://github.com/returnturn/200OK/wiki/API-List/#get-comments)**
    * **Description:** Get comments of single post on our server using a node account.
    * **Method:** GET
    * **Example Body:** None
    * **Response:** A JSON file containing all comments for a single public posts on our server. Comment author information included. 
    * **Example Response:** 
    ```
    {
        "query": "comments",
        "count": 1,
        "comments": [
            {
                "author": {
                    "displayName": "Yipu2new name",
                    "date_joined": "2020-03-19",
                    "last_login": "2020-03-19",
                    "bio": "This guy is too lazy to write a bio...",
                    "github": "",
                    "host": "127.0.0.1:8000",
                    "url": "",
                    "avatar": "/media/avatar/default-avatar.png"
                },
                "comment": "afsdfasd",
                "contentType": "text",
                "published": "2020-03-19T07:16:52.098985Z",
                "id": "a4b05164-71fb-4095-9288-c16f935fa66a"
            }
        ]
    }
    ```
    
    * **<a id='post-comments'></a>[Post commets of single post](https://github.com/returnturn/200OK/wiki/API-List/#post-comments)**
    * **Description:** Post comments to single post on our server using a node account. Then get response JSON file tells the comment has been added successfully or failed.
    * **Method:** POST
    * **Example Body:** 
    ```
    {
        "query": "addComment",
        "post":"http://127.0.0.1:5000/posts/6ca01532-cb23-4c9a-afde-6b5b3a8a2d06",
        "comment":{
            "author":{
            "id":"http://127.0.0.1:8000/author/d90eabf4-78ad-48dd-acb1-55e66470ddaf",
            "host":"http://127.0.0.1:5454/",
            "displayName":"Yipu1_coolest",
            "url":"http://127.0.0.1:8000/author/d90eabf4-78ad-48dd-acb1-55e66470ddaf"
            },
        "comment":"a new comment",
        "contentType":"text/plain",
        "published":"2029-03-27T13:07:04+00:00",
        "id":"de305d54-75b4-431b-adb2-eb6b9e546013"
        }
    }
    ```
    * **Response:** Post a JSON body containing comments to post on our server.
    * **Example Success Response:** 
    ```
    {
        "query": "addComment",
        "success": true,
        "message": "Comment Added"
    }
    ```
    * **Example Failed Response:** 
    ```
    {
        "query": "addComment",
        "success": false,
        "message": "Comment Not Allowed"
    }
    ```
    
* **<a id="author_posts"></a>[/service/author/posts](https://github.com/returnturn/200OK/wiki/API-List/#author_posts)**
    * **Description:** Get all posts that given user can see on our server.
    * **Method:** GET
    * **Required Header:** 
    ```
    {
        x-user-id:'{str:author_id}'
    }
    ```
    * **Response:** A JSON file containing all posts based on visibility to given author on our server. Post author information and comments on post included. Pagination not implemented.
    * **Example Response:**     
    ```
    {
        "query": "posts",
        "count": 2,
        "size": 20,
        "posts": [
            {
                "title": "Hello",
                "source": "https://cmput404projecttestserver1.herokuapp.com/posts/0ea7bf22-8bdd-43dc-b71a-7c09082299fa",
                "origin": "https://cmput404projecttestserver1.herokuapp.com/posts/0ea7bf22-8bdd-43dc-b71a-7c09082299fa",
                "description": "No description",
                "contentType": "text/plain",
                "content": "chou yan ma bro~",
                "author": {
                    "id": "https://cmput404projecttestserver1.herokuapp.com/author/3634e82f-a23a-4345-bbc5-64624e3988fb",
                    "displayName": "Yipu Chen",
                    "github": "",
                    "host": "https://cmput404projecttestserver1.herokuapp.com/",
                    "url": "https://cmput404projecttestserver1.herokuapp.com/author/3634e82f-a23a-4345-bbc5-64624e3988fb",
                    "bio": "This guy is too lazy to write a bio..."
                },
                "categories": [],
                "published": "2020-04-07T23:50:50.416979-06:00",
                "id": "0ea7bf22-8bdd-43dc-b71a-7c09082299fa",
                "visibility": "PUBLIC",
                "unlisted": false,
                "count": 0,
                "size": 5,
                "next": "https://cmput404projecttestserver1.herokuapp.com/posts/0ea7bf22-8bdd-43dc-b71a-7c09082299fa/comments",
                "comments": [],
                "visibleTo": []
            },
            {
                "title": "Hello",
                "source": "https://cmput404projecttestserver1.herokuapp.com/posts/1f37e0ce-64c2-4e76-86bb-1af5cf8847cd",
                "origin": "https://cmput404projecttestserver1.herokuapp.com/posts/1f37e0ce-64c2-4e76-86bb-1af5cf8847cd",
                "description": "No description",
                "contentType": "text/plain",
                "content": "yo~",
                "author": {
                    "id": "https://cmput404projecttestserver1.herokuapp.com/author/17d09816-4072-4315-9791-60cc1eb74006",
                    "displayName": "Mat",
                    "github": "",
                    "host": "https://cmput404projecttestserver1.herokuapp.com/",
                    "url": "https://cmput404projecttestserver1.herokuapp.com/author/17d09816-4072-4315-9791-60cc1eb74006",
                    "bio": "This guy is too lazy to write a bio..."
                },
                "categories": [],
                "published": "2020-04-07T23:42:49.931481-06:00",
                "id": "1f37e0ce-64c2-4e76-86bb-1af5cf8847cd",
                "visibility": "PUBLIC",
                "unlisted": false,
                "count": 0,
                "size": 5,
                "next": "https://cmput404projecttestserver1.herokuapp.com/posts/1f37e0ce-64c2-4e76-86bb-1af5cf8847cd/comments",
                "comments": [],
                "visibleTo": []
            }
        ]
    }
    ```
    
* **<a id="author_id_posts"></a>[/service/author/{str:author_id}/posts](https://github.com/returnturn/200OK/wiki/API-List/#author_id_posts)**
    * **Description:** Get all posts posted by given user on our server.
    * **Method:** GET
    * **Required Header:** 
    ```
    {
        x-user-id:'{str:author_id}'
    }
    ```
    * **Response:** A JSON file containing all posts posted by given author on our server. Post author information and comments on post included. Pagination not implemented.
    * **Example Response:**     
    ```
    {
        "query": "posts",
        "count": 1,
        "size": 20,
        "posts": [
            {
                "title": "Hello",
                "source": "https://cmput404projecttestserver1.herokuapp.com/posts/1f37e0ce-64c2-4e76-86bb-1af5cf8847cd",
                "origin": "https://cmput404projecttestserver1.herokuapp.com/posts/1f37e0ce-64c2-4e76-86bb-1af5cf8847cd",
                "description": "No description",
                "contentType": "text/plain",
                "content": "yo~",
                "author": {
                    "id": "https://cmput404projecttestserver1.herokuapp.com/author/17d09816-4072-4315-9791-60cc1eb74006",
                    "displayName": "Mat",
                    "github": "",
                    "host": "https://cmput404projecttestserver1.herokuapp.com/",
                    "url": "https://cmput404projecttestserver1.herokuapp.com/author/17d09816-4072-4315-9791-60cc1eb74006",
                    "bio": "This guy is too lazy to write a bio..."
                },
                "categories": [],
                "published": "2020-04-07T23:42:49.931481-06:00",
                "id": "1f37e0ce-64c2-4e76-86bb-1af5cf8847cd",
                "visibility": "PUBLIC",
                "unlisted": false,
                "count": 0,
                "size": 5,
                "next": "https://cmput404projecttestserver1.herokuapp.com/posts/1f37e0ce-64c2-4e76-86bb-1af5cf8847cd/comments",
                "comments": [],
                "visibleTo": []
            }
        ]
    }
    ```
    
* **<a id="author"></a>[/service/author/{str:author_id}](https://github.com/returnturn/200OK/wiki/API-List/#author)**
    * **Description:** Get information of given author.
    * **Method:** GET
    * **Required Header:** 
    ```
    {
        x-user-id:'{str:author_id}'
    }
    ```
    * **Response:** A JSON file containing all infomations of given author.
    * **Example Response:**     
    ```
    {
        "id": "https://cmput404projecttestserver1.herokuapp.com/author/17d09816-4072-4315-9791-60cc1eb74006",
        "displayName": "Mat",
        "github": "",
        "host": "https://cmput404projecttestserver1.herokuapp.com/",
        "url": "https://cmput404projecttestserver1.herokuapp.com/author/17d09816-4072-4315-9791-60cc1eb74006",
        "bio": "This guy is too lazy to write a bio..."
    }
    ```
    
* **<a id="author_friends"></a>[/service/author/{str:author_id}](https://github.com/returnturn/200OK/wiki/API-List/#author_friends)**
    * **Description:** Get all friends of given author.
    * **Method:** GET
    * **Required Header:** 
    ```
    {
        x-user-id:'{str:author_id}'
    }
    ```
    * **Response:** A JSON file containing all friends of given author from local server and remote server, which stored in a list.
    * **Example Response:**     
    ```
    {
        "query": "friends",
        "authors": [
            "https://cmput404projecttestserver1.herokuapp.com/author/77c2a6bb-bd7e-42d4-8b3f-ce74f28be9e5"
        ]
    }
    ```
    
* **<a id="author_friendship"></a>[/service/author/{str:author1_id}/friends/{str:author2_id}](https://github.com/returnturn/200OK/wiki/API-List/#author_friendship)**
    * **Description:** Check friendship of given two authors.
    * **Method:** GET
    * **Required Header:** 
    ```
    {
        x-user-id:'{str:author_id}'
    }
    ```
    * **Response:** A JSON file containing status of friednship, include two author_id in a list if they are friends, otherwise include empty list.
    * **Example Response:** 
    ```
    {
        "query": "friends",
        "friends": true,
        "authors": [
            "https://cmput404projecttestserver1.herokuapp.com/author/17d09816-4072-4315-9791-60cc1eb74006",
            "http://77c2a6bb-bd7e-42d4-8b3f-ce74f28be9e5"
        ]
    }
    ```

* **<a id="friendrequest"></a>[/service/friendrequest](https://github.com/returnturn/200OK/wiki/API-List/#friendrequest)**
    * **Description:** Get comments of single public post on our server using a node account.
    * **Method:** GET
    * **Example Body:**     
    ```
    {
         "query":"friendrequest",
         "author": {
             "id":"43fffb25-b2e4-4980-a10b-dce847cfdc9a",
              "host":"http://127.0.0.1:5000/",
              "displayName":"Yipu1_5000",
              "url":"http://127.0.0.1:5000/author/43fffb25-b2e4-4980-a10b-dce847cfdc9a"
         },
         "friend": {
             "id":"d90eabf4-78ad-48dd-acb1-55e66470ddaf",
             "host":"http://127.0.0.1:8000/",
             "displayName":"Yipu1_coolest",
             "url":"http://127.0.0.1:8000/author/d90eabf4-78ad-48dd-acb1-55e66470ddaf"
         }
    }
    ```

    * **Response:** Post a JSON body containing author(myself) and friend(target) information to our server. Then get a JSON file that contains friendship.
    * **Example Response:** 
    ```
    {
        "query": "friends",
        "success": true,
        "authors": [
            "http://127.0.0.1:5000/author/43fffb25-b2e4-4980-a10b-dce847cfdc9a",
            "http://127.0.0.1:8000/author/d90eabf4-78ad-48dd-acb1-55e66470ddaf"
        ]
    }

***

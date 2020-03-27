***
# **API List**
***
1. **[/service/posts](#posts)**
2. **[/service/posts/{str:post_id}](#single-post)**
    * **Notice: currently it only retrieve the public single post**
4. **[/service/posts/{str:post_id}/comments](#comments)**
5. **[/service/friendrequest](#friendrequest)**
***

# **API Details**
* <a id="posts"></a>[/service/posts](https://github.com/returnturn/200OK/wiki/API-List/#posts)
    * **Description:** Get all public posts on our server using a node account.
    * **Method:** GET
    * **Body:** None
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
* <a id="single-post"></a>[/service/posts/{str:post_id}](https://github.com/returnturn/200OK/wiki/API-List/#posts)
* <a id="comments"></a>[/service/posts/{str:post_id}/comments](https://github.com/returnturn/200OK/wiki/API-List/#posts)
* <a id="friendrequest"></a>[/service/friendrequest](https://github.com/returnturn/200OK/wiki/API-List/#posts)

***

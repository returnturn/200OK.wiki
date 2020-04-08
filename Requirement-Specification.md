_**Provided below are given user stories. They are accompanied by a rationale which is presented through collaboration within our team.**_


***
* **[Main Concepts](#main)**
* **[Author](#author)**
* **[Server Admin](#admin)**
***

|<a id="main"></a>[Main Concepts](https://github.com/returnturn/200OK/wiki/Requirement-Specification/_edit#main)||
| --- | --- |
|**Author**|<ul><li>Make posts</li><li>Make friends</li><li>Befriends other authors</li></ul>|
|**Server Admin**|<ul><li>Manages a node</li><li>Allows people to sign up</li><li>Responsible for private data :(</li></ul>|
|**Follow**|<ul><li>Friend another author without an accepted friend request</li></ul>|
|**Friend**|<ul><li>Friend another author and they accept the friend request</li></ul>|
|**Server**|<ul><li>A host that hosts authors and vouches for them</li></ul>|
|**Restful service**|<ul><li>The model of the service and its API</li></ul>|
|**UI**|<ul><li>The HTML/CSS/JS coated version user interface</li></ul>|
|**FOAF**|<ul><li>Friend of a friend</li></ul>|

:heavy_check_mark:  :Done
:o: : In Process
:x: : Not Done 

|Status|<a id="author"></a>[Author](https://github.com/returnturn/200OK/wiki/Requirement-Specification/#author)|User Stories|
| --- | --- | --- |
|:heavy_check_mark: |**US 01.01**|As an author I want to make posts.|
|:heavy_check_mark: |**US 01.02**|As an author I want to edit posts.|
|:heavy_check_mark:|**US 01.03**|As an author, posts I create can link to images.|
|:heavy_check_mark: |**US 01.04**|As an author, posts I create be private to me.|
|:heavy_check_mark:|**US 01.05**|As an author, posts I create be private to another author.|
|:heavy_check_mark: |**US 01.06**|As an author, posts I create be private to my friends.|
|:heavy_check_mark: |**US 01.07**|As an author, posts I create be private to friends of friends.|
|:heavy_check_mark: |**US 01.08**|As an author, posts I create be private to only friends on my host.|
|:heavy_check_mark: |**US 01.09**|As an author, posts I create can be public.|
|:heavy_check_mark: |**US 01.10**|As an author, posts I make can be in simple plain text.|
|:heavy_check_mark: |**US 01.11**|As an author, posts I make can be in markdown (commonMark is good).|
|:heavy_check_mark: |**US 01.12**|As an author, I want a consistent identity per server.|
|:x:|**US 01.13**|As an author, I want to pull in my github activity to my “stream”.|
|:heavy_check_mark: |**US 01.14**|As an author, I want to post posts to my “stream”.|
|:heavy_check_mark: |**US 01.15**|As an author, I want to delete my own posts.|
|:heavy_check_mark: |**US 01.16**|As an author, I want to befriend local authors.|
|:heavy_check_mark: |**US 01.17**|As an author, I want to befriend remote authors.|
|:heavy_check_mark: |**US 01.18**|As an author, I want to feel safe about sharing images and posts with my friends – images should not publicly accessible without authentication.|
|:heavy_check_mark: |**US 01.19**|As an author, I want un-befriend local and remote authors.|
|:heavy_check_mark: |**US 01.20**|As an author, I want to be able to use my web-browser to manage my profile.|
|:heavy_check_mark: |**US 01.21**|As an author, I want to be able to use my web-browser to manage/author my posts.|
|:heavy_check_mark: |**US 01.22**|As an author, other authors cannot modify my data.|
|:heavy_check_mark: |**US 01.23**|As an author, I want to comment on posts that I can access.|
|:heavy_check_mark: |**US 01.24**|As an author, my server will know about my friends.|
|:heavy_check_mark: |**US 01.25**|As an author, When I befriend someone it follows them, only when the other authors befriends me do I count as a real friend.|
|:heavy_check_mark: |**US 01.26**|As an author, I want to know if I have friend requests.|
|:heavy_check_mark: |**US 01.27**|As an author I should be able to browse the public posts of everyone.|
|:heavy_check_mark: |**US 01.28**|As an author I should be able to browse the posts of others depending on my status.|
|:heavy_check_mark:|**US 01.29**|As an author, I want to be able to make posts that are unlisted, that are publicly shareable by URI alone (or for embedding images).|


|Status|<a id="admin"></a>[Server Admin](https://github.com/returnturn/200OK/wiki/Requirement-Specification/_edit#admin)|User Stories|
| --- | --- | --- |
|:heavy_check_mark:|**US 02.01**|As a server admin, images can be hosted on my server.|
|:heavy_check_mark: |**US 02.02**|As a server admin, I want to host multiple authors on my server.|
|:heavy_check_mark:|**US 02.03**|As a server admin, I want to share or not share posts with users on other servers.|
|:heavy_check_mark:|**US 02.04**|As a server admin, I want to share or not share images with users on other servers.|
|:heavy_check_mark: |**US 02.05**|As a server admin, I want to be able add, modify, and remove authors.|
|:heavy_check_mark:|**US 02.06**|As a server admin, I want to be able allow users to sign up but require my OK to finally be on my server.|
|:heavy_check_mark:|**US 02.07**|As a server admin, I don’t want to do heavy setup to get the posts of my author’s friends.|
|:heavy_check_mark: |**US 02.08**|As a server admin, I want a restful interface for most operations.|
|:heavy_check_mark: |**US 02.09**|As a server admin, I want to be able to add nodes to share with.|
|:heavy_check_mark: |**US 02.10**|As a server admin, I want to be able to remove nodes and stop sharing with them.|
|:heavy_check_mark: |**US 02.11**|As a server admin, I can limit nodes connecting to me via authentication.|
|:heavy_check_mark: |**US 02.12**|As a server admin, node to node connections can be authenticated with HTTP Basic Auth.|
|:heavy_check_mark:  |**US 02.13**|As a server admin, I can disable the node to node interfaces for connections that are not authenticated!|


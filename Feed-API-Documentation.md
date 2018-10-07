Feed is news which composed (posted) by users. It could be a `Photo set, Video set, Article, ...`

## 1. GET All Feed list

_URL API_: **GET `/api/v1/f/`**

_Require Authenticated_: **NO**

_Allowed Params_:
* **cursor**: Use for pagination (/api/v1/f/?cursor=cD0yMDE4LTA5LTIyKzEyJTNBNTYlM0EyOC41NDY1NDglMkIwMCUzQTAw)
* **per_page**: Use for changing number of objects per load (/api/v1/f/?per_page=3)
* **user__username**: Filter by Username (/api/v1/f/?user__username=duongnuhabang)

_Description_: Get all feeds which posted by everyone

***


## 2. GET Feed Detail

_URL API_: **GET `/api/v1/f/${_feedID}/`** (Ex: /api/v1/f/28/)

_Require Authenticated_: **NO**

_Response results_:

1. `user {}` : **DEFAULT JSON** which display user who posting feed (better if create a GLOBAL VIEW because it will be reused in the other views)

2. `editable`: Define whether user could edit feed or not.

3. `request_reacted`: Define request user's reaction. View **Reaction API Documentation**.

4. `date`: Time to post feed.

5. `feedcontent`: All things which belongs to feed (photos, videos, ..). For object Block in feedcontent array:

##### `display_type`: Feed display type.
* 0: 'Text Only'
* 1: 'Photo Only'
* 2: 'Video Only'
* 3: 'Article Upload'
* 4: 'Share a feed'

##### `data`: Feed display data.
* `type`: Photo or Video block
* `order_num`: Order Number of block
* `data`: Data of block (`file` is URL, `annotations` is all Annotations Tags (view **Annotations Tags API Documentation**)

6. `text`: Feed text (HTML).

7. `reactions`: Feed reactions.

8. `comments`: Comment

Photo resolution: 1 photo: 16 - 9, 2photos: 1:1
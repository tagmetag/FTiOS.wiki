## User Message config:

* `ROOM`: A room can **have at least two and can have more than two**.
* `MESSAGE`: User messages
* `ROOMPERSON`: User who participated Thread

Global API URL: `https://chapi.feedtrue.com`

# Create a Room

`POST /room/create/`

**Request fields:**
* `limit_user`: have choices (10, 30, 50, 100)
* `request_required`: True or False
* `name`: String, limit 100
* `description`: String, limit 200
* `requested_to`: Array of user id 

# Thread API

## Fetch Thread detail

When fetching detail of a Thread, you will gain Thread information, Thread participants, 5 lasted Thread messages.

`GET /thread/:thread_id/`

Response: 

# Message API

`POST /chat/`

Chat with another user have 2 options have 2 different PARAMS:

## Send Message

### Send the first message:

If request user send the first message to **that user**, use Param `to_user_id` to define **that user**:

Sample Request: `{content: <TEXT_CONTENT>, to_user_id: <USER_ID>}`

Then response, you will gain the `response.data.results.id`, which use for the second below option: Send into an existed Thread

### Send into an existed Thread (not the first message):

If chat into any thread, just use param `thread_id`

Sample Request: `{content: <TEXT_CONTENT>, thread_id: <USER_ID>}`

## Edit Message

`PATCH /message/<ID>/edit/`

Request: `{content: <TEXT_CONTENT>}`

Response: <Message Object>

## Delete a Message

`DELETE /message/<ID>/delete/`

Response:

* If id is not existed, response error with message: `Message ID which you want to delete is not existed.`
* If server error, response error with message: `Can't perform this action right now`
* If success, response success with message: `Successfully delete message`
## User Message config:

* `THREAD`: User conversations
* `MESSAGE`: User messages
* `THREADPERSON`: User who joined Thread

Global API URL: `localhost:3000/api/`

# USER DIRECTORY API DOCUMENTATION

Directory **is not relevant with User Followers**. In order to fetch User Directory, use:

`POST /my-message-threads/`

Response:

# MESSAGE API DOCUMENTATION

`POST /chat/`

Chat with another user have 2 options have 2 different PARAMS:

### Send the first message:

If request user send the first message to **that user**, use Param `to_user_id` to define **that user**:

Params: `{content: <TEXT_CONTENT>, to_user_id: <USER_ID>}`

Then response, you will gain the `response.data.results.id`, which use for the second below option: Send into an existed Thread

### Send into an existed Thread (not the first message):

If chat into any thread, just use param `thread_id`

Params: `{content: <TEXT_CONTENT>, thread_id: <USER_ID>}`
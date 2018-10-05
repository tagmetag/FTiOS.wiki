## Comment API Document

### Send a comment to server (React & Change React)

**POST `/comments/create/`**

Demo Data transmit: { content_type: {ct_name}, object_id: {ct_id}, comment: <Text>, parentID: <Interger, allow Null> } }

### Delete a Comment

**DELETE `/comments/${id}/delete/`**

### Edit a Comment

**PATCH `/comments/${id}/edit/`**

Demo Data transmit: { comment: <Text> }
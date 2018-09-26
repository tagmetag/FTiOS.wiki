## Reaction Types

There are 5 reaction types with key:

1. key: LOVE (Primary display)
2. key: LAUGH
3. key: WOW
4. key: SAD
5. key: ANGRY

_Display style_: When holding in button LOVE **2 seconds**, a list of all reactions display (Facebook and Weibo Style)

## Reaction Icons

Some Icons with react types

https://drive.google.com/drive/u/0/folders/1qRboD3EvOy5voWpiabZvCPR1teYNFoUM


## `request_reacted`

`request_reacted` field is define _What **react type** of request user_

`request_reacted = [key]`
(Ex: `request_reacted = 'LOVE'`)

## Reaction API Document

### Send a react to server (React & Change React)

**POST `/react/`**

Demo Data transmit: { content_type: {ct_name}, object_id: {ct_id}, react_type: {react_type} }

_Example_: If you want to react LOVE with video 44, transmit: `{ content_type: 'video', object_id: 6, react_type: 'LOVE' }`

### Remove a react (Un-React)

**POST `/react/dis/`**

Demo data tranmit: `{ content_type: {ct_name}, object_id: {ct_id} }`
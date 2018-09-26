## Saved key

Saved key is a **Boolean** field

* true
* false

## Display type

When saved, icon grey filled

When not saved, icon not grey filled.

## Saved Icons

https://drive.google.com/drive/u/0/folders/1MK7rPPrRP6pBIFbQpKMnOkigzCSfUB9P


## `saved` field

`saved` field is define whether Request User `saved` something (feed, video, photo) or not

## Save API Document

### Save

**POST `/api/v1/saved/<ct_name>/<ct_id>/`**

_Example_: If you save feed with ID = 98, POST `/api/v1/saved/feed/98/`

### Remove a Saved

**POST `/api/v1/saved/<ct_name>/<ct_id>/unsave/`**

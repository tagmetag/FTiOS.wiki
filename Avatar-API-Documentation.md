User Avatar could be **PHOTO** or **VIDEO**, have primary key is `ID`.

## JSON

`"avatar": "http://localhost:8000/media/users/22/21_77.jpg",`

## Upload Avatar for Profile

POST `/api/v1/users/account/upload_avatar/`

Demo JSON: `{ 'file': <FILE VIDEO or IMAGE> }`

Required: Photo is **SQUARE**, <= 10MB

Response: `{ 'message': 'Avatar successfully uploaded' }`

## Remove current Avatar from Profile

POST `/api/v1/users/account/remove_avatar/`

Response: `{ 'message': 'Avatar successfully removed' }`
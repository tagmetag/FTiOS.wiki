User Avatar could be **PHOTO** or **VIDEO**, have primary key is `ID`.

Global user Avatar have JSON like this:


`"avatar": {
   "type": "photo",
   "data": {
      "id": 77,
      "file": "http://localhost:8000/media/users/22/21_77.jpg"
   }
},`

1. `type`: `photo` or `video`
2. `data`: `file` is file of video or photo
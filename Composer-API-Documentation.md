# Here is all Composer API

**Composer API**: Photo, Video, Article (Blog), ..

**Required**: Authenticated

## Photo Composer API

POST `/composer/photo/`

Type: MultiPart FormData
Request data:
* `image_file: [<Image File>, <Image File>, <Image File>]`: Array of uploaded images, limit **10**.
* `privacy`: 0, 1 or 2 - **[View Privacy API Documentation](https://github.com/feedgit/FTiOS/wiki/Privacy-JSON-Documentation)** - **required**
* `feed.text: 'Example Text'` - **No required**

## Video Composer API

POST `/composer/video/`

Type: MultiPart FormData
Request data:
* `file: <Video File>`: **Object** uploaded video.
* `title` - **No required**
* `description` - **No required**
* `thumbnail` - **No required**
* `privacy`: 0, 1 or 2 - **[View Privacy API Documentation](https://github.com/feedgit/FTiOS/wiki/Privacy-JSON-Documentation)** - **required**
* `feed.text: 'Example Text'` - **No required**

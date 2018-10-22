# Here is all Composer API

**Composer API**: Photo, Video, Article (Blog), ..

**Required**: Authenticated

## Photo Composer API

POST `/composer/photo/`

Type: MultiPart FormData
Request data:
* `image_files: [<Image File>, <Image File>, <Image File>]`: Array of uploaded images, limit **10**.
* `image_data: [{ id: <filename_with_extension_1>, caption: <caption_text1> }, { id: <filename_with_extension_2>, caption: <caption_text2> }]`: Json type
* `privacy`: 0, 1 or 2 - **[View Privacy API Documentation](https://github.com/feedgit/FTiOS/wiki/Privacy-JSON-Documentation)** - **required**
* `feed.text: 'Example Text'` - **No required**

## Video Composer API

#### URL
POST `/media/video/upload/`

#### DEMO data POST use FormData and VALIDATIONS:
* `file: <Video File>` (Multi = False - **required** - allowed_extensions=['mp4, avi, wmv', 'mpeg', '3gp', '3gp2', 'flv'])
* `title` (Text, not Blank)

# Here is all Composer API

**Composer API**: Photo, Video, Article (Blog), ..

**Required**: Authenticated

## Photo Composer API

POST `/photos/add/`

Demo data POST use FormData:
* `file: <Image File>`: Multi=True - **required**
* `privacy`: 0, 1 or 2 - **[View Privacy API Documentation](https://github.com/feedgit/FTiOS/wiki/Privacy-JSON-Documentation)** - **required**
* `feed.text: 'Example Text'` - **No required**

## Video Composer API

#### URL
POST `/media/video/upload/`

#### DEMO data POST use FormData and VALIDATIONS:
* `file: <Video File>` (Multi = False - **required** - allowed_extensions=['mp4, avi, wmv', 'mpeg', '3gp', '3gp2', 'flv'])
* `title` (Text, not Blank)

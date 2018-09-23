# Here is all Composer API

**Composer API**: Photo, Video, Article (Blog), ..

**Required**: Authenticated

## Photo Composer API

POST http://localhost:8000/api/v1/photos/add/

Demo data POST use FormData:
* `file: <Image File>`: Multi=True - **required**
* `privacy`: 0, 1 or 2 - **[View Privacy API Documentation](https://github.com/feedgit/FTiOS/wiki/Privacy-JSON-Documentation)** - **required**
* `feed.text: 'Example Text'` - **No required**

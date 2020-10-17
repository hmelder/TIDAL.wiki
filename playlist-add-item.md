#### Example Request
* Adding more than one track is possible by separating trackIds: ```{track_id},{track_id}```
##### Method
```POST```
##### Url
```https://api.tidal.com/v1/playlists/{uuid}/items?countryCode={country}```
##### onDupes Enums
```FAIL```\
```SKIP```\
```ADD```
##### Url-Encoded POST Parameter
```trackIds: {track_id}```\
```onArtifactNotFound: FAIL```\
```onDupes: {enum}```
##### Header
```authorization: Bearer {access_token}```
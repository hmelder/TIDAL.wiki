#### Example Request
##### Method
```GET```
##### Url
```https://api.tidal.com/v1/videos/{id}/playbackinfopostpaywall?countryCode={country}&videoquality={enum}&playbackmode={enum}&assetpresentation={enum}```
##### videoQuality Enums
```AUDIO_ONLY```\
```LOW```\
```MEDIUM```\
```HIGH```
##### playbackmode Enums
```STREAM```\
```OFFLINE```
##### assetPresentation Enums
```FULL```\
```PREVIEW```
##### Header
```authorization: Bearer {access_token}```
#### Example Response

``` yaml
{
  "videoId": 53654641,
  "streamType": "ON_DEMAND",
  "assetPresentation": "FULL",
  "videoQuality": "HIGH",
  "manifestMimeType": "application/vnd.tidal.emu",
  "manifest": "Base64 Encoded XML"
}
```
#### Definition
 + manifestMimeType: application/vnd.tidal.bts (DIRECT STREAM)
 + manifest (Base64 Encoded XML)

#### Example Decoded application/vnd.tidal.bts Manifest
``` yaml
{"mimeType":"application/vnd.apple.mpegurl","urls":["http://api.tidal.com/v1/videos/53654641/hls/something"]}
```
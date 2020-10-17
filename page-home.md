#### Example Request
##### Method
```GET```
##### Url
```https://api.tidal.com/v1/pages/home?countryCode={country}&deviceType={enums}```
##### deviceType Enums
```PHONE```\
```BROWSER```\
```DESKTOP```\
```TV```
##### Optional Url Parameter
```limit=100``` (Item Limit)\
```offset=10``` (Item Offset)
##### Header
```authorization: Bearer {access_token}```or\
```x-tidal-token: {client_id}``` (No Authentication Needed)

#### Example Response
```yaml
{
  "selfLink": null,
  "id": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "title": "Home",
  "rows": [
    {
      "modules": [
        {
          "id": "",
          "type": "MULTIPLE_TOP_PROMOTIONS",
          "width": 100,
          "title": "",
          "description": "",
          "preTitle": null,
          "items": [
            {
            }
          ]
        }
      ]
    },
    {
      "modules": [
        {
          "id": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
          "type": "MIXED_TYPES_LIST",
          "width": 100,
          "title": "Recently Played",
          "description": "",
          "preTitle": null,
          "showMore": null,
          "supportsPaging": true,
          "quickPlay": true,
          "scroll": "HORIZONTAL",
          "pagedList": {
            "limit": 20,
            "offset": 0,
            "totalNumberOfItems": 20,
            "items": [
              {
              }
          }
        }
      ]
    },
    {
      "modules": [
        {
          "id": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
          "type": "TRACK_LIST",
          "width": 100,
          "title": "Suggested New Tracks",
          "description": "",
          "preTitle": null,
          "showMore": {
            "title": "View all",
            "apiPath": "pages/single-module-page/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/5/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/1"
          },
          "supportsPaging": false,
          "quickPlay": false,
          "listFormat": "COVERS",
          "scroll": "HORIZONTAL",
          "layout": null,
          "pagedList": {
            "limit": 5,
            "offset": 0,
            "totalNumberOfItems": 405,
            "items": [
              {
              }
            ],
          },
          "showTableHeaders": true
        }
      ]
    },
    {
      "modules": [
        {
          "id": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
          "type": "ALBUM_LIST",
          "width": 100,
          "title": "Suggested New Albums",
          "description": "",
          "preTitle": null,
          "showMore": {
            "title": "View all",
            "apiPath": "pages/single-module-page/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/5/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/1"
          },
          "supportsPaging": true,
          "quickPlay": false,
          "scroll": "HORIZONTAL",
          "listFormat": null,
          "pagedList": {
            "limit": 20,
            "offset": 0,
            "totalNumberOfItems": 131,
            "items": [
              {
              }
        }
      ]
    },
    {
      "modules": [
        {
          "id": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
          "type": "MIX_LIST",
          "width": 100,
          "title": "Producers & Songwriters",
          "description": "Discover who's behind the music you listen to",
          "preTitle": null,
          "showMore": {
            "title": "View all",
            "apiPath": "pages/single-module-page/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/5/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/1"
          },
          "supportsPaging": false,
          "quickPlay": false,
          "scroll": "HORIZONTAL",
          "listFormat": null,
          "pagedList": {
            "limit": 30,
            "offset": 0,
            "totalNumberOfItems": 20,
            "items": [
              {
              }
        }
      ]
    },
    {
      "modules": [
        {
          "id": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
          "type": "ALBUM_LIST",
          "width": 100,
          "title": "Master Quality Authenticated Albums",
          "description": "",
          "preTitle": null,
          "showMore": {
            "title": "View all",
            "apiPath": "pages/single-module-page/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/5/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/3"
          },
          "supportsPaging": false,
          "quickPlay": false,
          "scroll": "HORIZONTAL",
          "listFormat": null,
          "pagedList": {
            "limit": 15,
            "offset": 0,
            "totalNumberOfItems": 480,
            "items": [
              {
              }
        }
      ]
    }     
}
```
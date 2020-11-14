###### Artists

[```GET artists/{id}```][+](artist)

[```GET artists/{id}/bio```][+](artist-bio)

[```GET artists/{id}/links```][+](artist-links)

[```GET artists/{id}/mix```][+](artist-mix)

[```GET artists/{id}/toptracks```][+](artist-toptracks)

[```GET artists/{id}/videos```][+](artist-videos)

[```GET artists/{id}/albums```][+](artist-albums)
###### Albums

[```GET albums/{id}```][+](album)

[```GET albums/{id}/credits```][+](album-credits)

[```GET albums/{id}/items```][+](album-items)

[```GET albums/{id}/items/credits```][+](album-items-credits)

[```GET albums/{id}/review```][+](album-review)
###### Playlists

[```POST playlists/{uuid}/items```][+](playlist-add-item)

[```DELETE playlists/{uuid}```][+](playlist-delete)

[```DELETE playlists/{uuid}/items/{indices}```][+](playlist-delete-item)

[```GET playlists/{uuid}```][+](playlist)

[```GET playlists/{uuid}/items```][+](playlist-items)

[```GET playlists/{uuid}/recommendations/items```][+](playlist-recommendations-items)

[```POST playlists/{uuid}/items/{indices}```][+](playlist-add-item)

[```POST playlists/{uuid}/items/{index}/replace```][+](404)

[```POST playlists/{uuid}```][+](playlist-rename)
###### Tracks

[```GET tracks/{id}/contributors```][+](track-contributors)

[```GET tracks/{id}/mix```][+](track-mix)

[```GET tracks/{id}/streamUrl```][+](track-streamUrl)

[```GET tracks/{id}/playbackinfopostpaywall```][+](track-playbackinfopostpaywall)

[```GET tracks/{id}/playbackinfoprepaywall```][+](track-playbackinfoprepaywall)

[```GET tracks/{id}```][+](track)
###### Videos

[```GET videos/{id}/contributors```][+](video-contributors)

[```GET videos/{id}/streamUrl```][+](video-streamUrl)

[```GET videos/{id}/playbackinfopostpaywall```][+](video-playbackinfopostpaywall)

[```GET videos/{id}/playbackinfoprepaywall```][+](video-playbackinfoprepaywall)

[```GET videos/{id}```][+](video)
###### Mixes

[```GET mixes/{mixId}/items```][+](mix-items)
###### User
[```POST users/{userId}/facebook```][+](404)

[```POST users/{userId}/favorites/albums```][+]()

[```POST users/{userId}/favorites/artists```][+]()

[```POST users/{userId}/favorites/playlists```][+]()

[```POST users/{userId}/favorites/tracks```][+]()

[```POST users/{userId}/favorites/videos```][+]()

[```POST users/{userId}/clients/{clientId}/offline/albums```][+]()

[```POST users/{userId}/clients/{clientId}/offline/playlists```][+]()

[```POST users/{userId}/playlists```][+]()

[```GET users/facebook/acceptedEULA```][+](404)

[```GET users/{userId}/clients```][+]()

[```GET users/{userId}/favorites/ids```][+]()

[```GET users/{userId}/favorites/albums```][+]()

[```GET users/{userId}/favorites/artists```][+]()

[```GET users/{userId}/playlistsAndFavoritePlaylists```][+]()

[```GET users/{userId}/favorites/playlists```][+]()

[```GET users/{userId}/favorites/tracks```][+]()

[```GET users/{userId}/favorites/videos```][+]()

[```GET users/{userId}/handovertoken```][+](404)

[```GET users/{userId}/clients/{clientId}/offline/albums```][+]()

[```GET users/{userId}/clients/{clientId}/offline/playlists```][+]()

[```DELETE users/{userId}/clients/{clientId}/offline/all```][+]()

[```DELETE users/{userId}/facebook```][+](404)

[```DELETE users/{userId}/favorites/albums/{albumId}```][+]()

[```DELETE users/{userId}/favorites/artists/{artistId}```][+]()

[```DELETE users/{userId}/favorites/playlists/{uuid}```][+]()

[```DELETE users/{userId}/favorites/tracks/{trackId}```][+]()

[```DELETE users/{userId}/favorites/videos/{videoId}```][+]()

[```DELETE users/{userId}/clients/{clientId}/offline/albums/{albumId}```][+]()

[```DELETE users/{userId}/clients/{clientId}/offline/playlists/{playlistUuid}```][+]()

[```POST users/{userId}/subscription/updateWithAmazon```][+](404)

[```POST users/{userId}/image```][+](user-image-update)
###### Pages
[```GET pages/home```][+](page-home)

[```GET pages/explore```][+](page-explore)

[```GET pages/videos```][+](page-videos)

[```GET pages/mix```][+](page-mix)

[```GET pages/my_collection_my_mixes```][+](page-mymix)
###### Search
[```GET search/albums```][+](search-albums)

[```GET search/artists```][+](search-artists)

[```GET search/playlists```][+](search-playlists)

[```GET search```][+](search)

[```GET search/tracks```][+](search-tracks)

[```GET search/videos```][+](search-videos)
###### Widevine

[```POST drm/licenses/widevine```][+](404)

[```POST streamingprivileges/tokens```][+](404)

###### Authentication
[```POST oauth2/token```][+](auth-token)

[```GET authorize```][+](404)

[```POST oauth2/device_authorization```][+](auth-device_authorization)

[```GET users/{userId}/loginToken```][+](loginToken)

[```POST login/username```][+](auth-username-password)

[```POST logout```][+](log-out)

###### Miscellaneous
[```GET country```][+](404)

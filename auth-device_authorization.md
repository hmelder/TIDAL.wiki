#### Example Request
##### Method
```POST```
##### Url
```https://auth.tidal.com/v1/oauth2/device_authorization```
##### Url-Encoded POST Parameter
```client_id: {client_id}```\
```scope: r_usr+w_usr+w_sub```
##### Header
```authorization: Bearer {access_token}```
#### Example Response

``` yaml
{
  "deviceCode": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxxx",
  "userCode": "AFIDU",
  "verificationUri": "link.tidal.com",
  "verificationUriComplete": "link.tidal.com/AFIDU",
  "expiresIn": 300,
  "interval": 2
}
```
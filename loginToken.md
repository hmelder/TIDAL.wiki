### Get User Auth-Token
#### Example Request
##### Method
```GET```
##### Url
```https://api.tidal.com/v1/users/{userId}/loginToken?countryCode={country}```
##### Header
```authorization: Bearer {access_token}```
#### Example Response
```yaml
{
  "authenticationToken": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

## API Documentation

#### Install

Used to create a clientID and uninstallKey when the user installs the extension

***Requires authorisation***

```http
  GET /api/install
```

Response:
```json
{
  "clientID": "example-client-id"
  "uninstallKey": "example-uninstall-key"
}
```

#### Uninstall

Handles data being removed when the extension is uninstalled

***Requires authorisation***

```http
  GET /api/uninstall
```

Response:
```json
{
  "message": "Extension uninstalled sucessfully"
}
```

#### Get Stats

Get the global stats for the extension

```http
  GET /api/stats
```
Response:
```json
{
    "removeAdCompanionSlots": 999,
    "removeAdsFromReccomendations": 999,
    "removeFeaturedBanners": 999,
    "removeForYouFromChannel": 999,
    "removeForYouFromSearch": 999,
    "removeFromRelatedSearches": 999,
    "removeLatestPostsFromSearch": 999,
    "removeLatestVideosFromSearch": 999,
    "removeNewChannelsFromSearch": 999,
    "removeNews": 999,
    "removePeopleAlsoSearchFor": 999,
    "removePeopleAlsoWatchedFromSearch": 999,
    "removePopups": 999,
    "removePreviouslyWatchedFromSearch": 999,
    "removeShortsExplore": 999,
    "removeShortsFromChannel": 999,
    "removeShortsFromSearch": 999,
    "removeShortsPlayback": 999,
    "removeShortsRemixingThisVideo": 999,
    "removeShortsWhileWatching": 999
}
```

#### Update Stats

Update the stats store

***Requires authorisation***

```http
  POST /api/updateStats
```

| Body | Type     | Description                       |
| :-------- | :------- | :-------------------------------- |
| `incomingStats`      | `Object` | **Required**. Data to update the stats store |

Request body example:
```json
  {
    "message": "Stats updated sucessfully"
  }
```

Response:
```json
  {
    "removeAdCompanionSlots": 999,
    "removeAdsFromReccomendations": 999,
    "removeFeaturedBanners": 999,
    "removeForYouFromChannel": 999,
    "removeForYouFromSearch": 999,
    "removeFromRelatedSearches": 999,
    "removeLatestPostsFromSearch": 999,
    "removeLatestVideosFromSearch": 999,
    "removeNewChannelsFromSearch": 999,
    "removeNews": 999,
    "removePeopleAlsoSearchFor": 999,
    "removePeopleAlsoWatchedFromSearch": 999,
    "removePopups": 999,
    "removePreviouslyWatchedFromSearch": 999,
    "removeShortsExplore": 999,
    "removeShortsFromChannel": 999,
    "removeShortsFromSearch": 999,
    "removeShortsPlayback": 999,
    "removeShortsRemixingThisVideo": 999,
    "removeShortsWhileWatching": 999
  }
```

#### me

Gets the information about the user from a given client ID. Used to verify the existence of a user primarily. Returns the timestamp of the user's install and the number of their install. E.g. the 505th install will get the install no 505

```http
  GET /api/me
```

Request body example:
```json
  {
    "clientID": "example-client-id"
  }
```

Response:
```json
  {
    "timestamp": 1713622800,
    "installNo": 420
  }
```



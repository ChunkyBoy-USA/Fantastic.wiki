# Spotify Authentication

| URL | Method | Description |
| --- | ------ | ----------- |
| /auth/spotify | `GET` | Authenticate with Spotify using OAuth|

Redirects user to Spotify's authentication endpoint. Upon successful authentication,
redirects user to the client at `http://localhost:3000` with a cookie containing the user ID
for future requests.

# Refresh Access Token

| URL | Method | Description |
| --- | ------ | ----------- |
| /refresh | `POST` | Get new accesstoken with refreshtoken |

**Request Body**: The current accesstoken and the refreshtoken
```
{
    refreshToken: {refreshToken},
    accessToken: {accessToken}
}
```
## Response
New accessToken and expiry time
```
{
    accessToken: {accessToken},
    newExpireTime: {expireTime}
}
```

# Search
| URL | Method | Description |
| --- | ------ | ----------- |
| /search?q={ query }&type={ type }&limit={ limit } | `GET` | Call spotify search endpoint for given input |

### Parameters
| Name | Description |
| ---- | ----------- |
| `query` | the input to search for |
| `type` | what type to search for e.g track, album |
| `limit` | the amount of results to return |

## Response
Response is as detailed here : https://developer.spotify.com/documentation/web-api/reference/search/search/

# Get Party Details with Party ID

| URL | Method | Parameters | Description |
| --- | ------ | ----------- | ---------- |
| /party/{ partyID } | `GET` | partyID : the party id to search for | Returns tracks and party information of given party ID |

### Example : 
`/party/12345`

## Response
Party details in the following format
```[
  {
    "room_id": "12345",
    "name":"testPlaylist",
    "tracks": [
      [
        {
          "votes": 1,
          "_id": "5e9e0866d78df799e7367362",
          "uri": "spotify:track:0GjEhVFGZW8afUYGChu3Rr",
          "name": "Dancing Queen",
          "artist": "ABBA",
          "album": "Arrival",
          "albumIcon": {
            "small": "https://i.scdn.co/image/ab67616d0000485170f7a1b35d5165c85b95a0e0",
            "large": "https://i.scdn.co/image/ab67616d0000b27370f7a1b35d5165c85b95a0e0"
          }
        },
        {
          "votes": 0,
          "_id": "5e9e0866d78df799e7367363",
          "uri": "spotify:track:3oEkrIfXfSh9zGnE7eBzSV",
          "artist": "ABBA",
          "name": "The Winner Takes It All",
          "album": "Super Trouper",
          "albumIcon": {
            "small": "https://i.scdn.co/image/ab67616d000048514d08fc99eff4ed52dfce91fa",
            "large": "https://i.scdn.co/image/ab67616d0000b2734d08fc99eff4ed52dfce91fa"
          }
        }
      ]
    ]
  }
] 
```

# Get Party Details with host ID

| URL | Method | Description |
| --- | ------ | ---------- |
| /party | `GET` | Return party details of host ID in cookie given after sign in |

## Response
Party details in the following format
```[
  {
    "id": "12345",
    "tracks": [
      [
        {
          "votes": 1,
          "_id": "5e9e0866d78df799e7367362",
          "uri": "spotify:track:0GjEhVFGZW8afUYGChu3Rr",
          "name": "Dancing Queen",
          "artist": "ABBA",
          "album": "Arrival",
          "albumIcon": {
            "small": "https://i.scdn.co/image/ab67616d0000485170f7a1b35d5165c85b95a0e0",
            "large": "https://i.scdn.co/image/ab67616d0000b27370f7a1b35d5165c85b95a0e0"
          }
        },
        {
          "votes": 0,
          "_id": "5e9e0866d78df799e7367363",
          "uri": "spotify:track:3oEkrIfXfSh9zGnE7eBzSV",
          "artist": "ABBA",
          "name": "The Winner Takes It All",
          "album": "Super Trouper",
          "albumIcon": {
            "small": "https://i.scdn.co/image/ab67616d000048514d08fc99eff4ed52dfce91fa",
            "large": "https://i.scdn.co/image/ab67616d0000b2734d08fc99eff4ed52dfce91fa"
          }
        }
      ]
    ]
  }
] 
```
# Update Party

| URL | Method | Description |
| --- | ------ | ---------- |
| /party | `POST` | Replace party details in database with body |

**Request Body** : The party id, and the updated tracks for the party.
```
{
    "id": "12345",
    "tracks": 
      [
        {
          "votes": 1,
          "name": "Dancing Queen",
          "uri": "spotify:track:0GjEhVFGZW8afUYGChu3Rr",
          "artist": "ABBA",
          "album": "Arrival",
          "albumIcon": {
            "small": "https://i.scdn.co/image/ab67616d0000485170f7a1b35d5165c85b95a0e0",
            "large": "https://i.scdn.co/image/ab67616d0000b27370f7a1b35d5165c85b95a0e0"
          }
        }
       ]
}
```
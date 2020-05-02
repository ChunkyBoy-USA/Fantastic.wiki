# Spotify Authentication
Authenticate with Spotify using OAuth

**URL** : /auth/spotify

**Method** : `GET`

Redirects user to Spotify's authentication endpoint. Upon successful authentication,
redirects user to the client at `http://localhost:3000` with a cookie containing the user ID
for future requests.

# Get Party Details with Party ID

**URL** : /party/{partyID}

**Method** : `GET`

**Request Parameter** : the party id to search for
```
/party/12345
```

## Response Messages
### Success
**Code** : `200 OK`

**Response** : Party details in the following format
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

# Get Party Details
Return party details to be used to populate host page after sign in. Reads id from user if in cookie 
that is given to the client after successful sign in.

**URL** : /party

**Method** : `GET`

## Response Messages
### Success

**Code** : `200 OK` 

**Response** : Party details in the following format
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

**URL** : /party

**Method** : `POST`

**Request Body** : The party id, and the updated tracks for the party.
```
{
    "id": "12345",
    "tracks": 
      [
        {
          "votes": 1,
          "_id": "5e9f68fe0aab73b103e78d85",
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
## Response Messages

### Success
**Code** : `200 OK`
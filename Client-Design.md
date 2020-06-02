
![](https://github.com/BennyChun/Group-9-Amethyst-Ant/blob/master/images/Front-end.PNG)

## API calls to Node.js server
  All normal API calls to Node.js backend are done via api.js.

## Playback
  To play/pause music, calls to Spotify API is needed. After the music is successfully played/paused, changes in the state of the music and the playlist are sent to the redux store via redux-thunk, then the updated playlist in the browser will be uploaded to the node.js server.

## Synchronisation
Synchronization between a host and guests is conducted through WebSocket.io; on the backend side, access_token will be refresh if it is expired and this included in the refresh.js; the frontend search music by calling endpoints in the search.js.<img src="https://github.com/BennyChun/Group-9-Amethyst-Ant/blob/master/images/Structure%20of%20synchronization.png" width="1100">


## Authentication
If a user wants to be a host, she must log in to her Spotify **premium account** and authorize the app(Fantastic). 

A user who enters a guest page(as a guest) does not need to log in. A guest can search for music, vote for music, but cannot listen to the music, or control the playback.





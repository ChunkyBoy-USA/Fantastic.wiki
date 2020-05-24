
![](https://github.com/BennyChun/Group-9-Amethyst-Ant/blob/master/images/Front-end.PNG)

## API calls to Node.js server
  All normal API calls to Node.js backend are done via api.js.

## Playback
  To play/pause music, calls to Spotify API is needed. After the music is successfully played/paused, changes in the state of the music and the playlist are sent to the redux store via redux-thunk, then the updated playlist in the browser will be uploaded to the node.js server.

## Authentication
If a user wants to be a host, she must login her Spotify premium account and authorize the app(Fantastic).





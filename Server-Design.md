## Architecture
<img src="https://github.com/BennyChun/Group-9-Amethyst-Ant/blob/master/images/backend_architecture.png" width="650" height="450">

The backend uses Node and Express. Application data is stored in a Mongodb Atlas cluster. More details about the backend endpoints can be found in the [[API documentation | API Documentation]]

## Database 
Data for users and parties are stored inside the mongodb database. The following is the database schema that the app follows:

### Track Object
- **uri**: The Spotify uri used to identify the track
- **name**: The name of the track
- **album**: The name of the album the track belongs to
- **artist**: The artist the track belongs to
- **votes**: The number of votes the track has
- **albumIcon**: The album cover for the track. Stored in 2 sizes, small and large
- **play_state**: Whether the track is currently being played

### Party Object
- **name**: The name of the party
- **id**: A randomly generated id when user creates party
- **currentTrack**: The track that is currently selected in the party
- **tracks[]**: List of track objects

### Host Object
- **id**: The Spotify id of the host
- **name**: The Spotify name of the host
- **accessToken**: The accessToken for the user
- **refreshToken**: The refreshToken for the user
- **expireTime**: The time at which the refreshToken will expire
- **playlist**: A party object

## Websocket
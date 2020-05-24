# Meeting Record
## 180320
We wrote a draft for our proposal and assign different parts for everyone.
The screenshot is a record for this meeting.
https://drive.google.com/file/d/1tqqJTNjVBzZUkDR6GO7Dv33FYFu1QPZ4/view?usp=sharing


## 210320
We finished our parts for the proposal and had a peer-review for each other.
We reformat the draft into a formal document.

## 230320 
Added some items into the Trello, and everyone gets assigned different jobs: https://trello.com/invite/b/UJYF447D/f485825386ead0b9bd0411ef57f9b409/compsci732-softeng750
1. Decide to use Firebase for our database.
2. Use the same check-style file to keep our code in the same style, and decide which style should use.
3. Need a Spotify account to investigate Spotify API 
4. Get up Git branches stuff.
5. Make a prototype for our UI and assign different pages for everyone.
6. Use Mockplus to do the prototype.


## 300320 
1. Go over the code styles and prototypes:  
Guest Page: https://github.com/BennyChun/Group-9-Amethyst-Ant/blob/master/images/prototype_guest_page.png  
Host Page: https://github.com/BennyChun/Group-9-Amethyst-Ant/blob/master/images/prototype_host_page.png  
Main Page: https://github.com/BennyChun/Group-9-Amethyst-Ant/blob/master/images/prototype_main_page.png  
2. List components which we should implement next.
3. Create a precise list we expect for each component.

## 070420
This meeting was more focused on the backend implementation of the app, as most of the focus has been on the frontend up until now. The individual components for the frontend were completed last week, and just needed to be put together for the page layouts. The main points covered during the meeting was:
* Going through the application and noting down the possible endpoints that we want to implement on the server side.
* Talking over the general design of the database; what fields we needed to store inside. We decided on the party id, playlist, host userID, party name, and other settings such as maximum track length. These may still be changed.

Before the next meeting, we would like to have done:
* General design of the database
* Oauth authentication with spotify
* Routing and page layouts for the frontend using components created last week
* Incorporating redux into frontend
* List and description of API end points we need for the backend
* Investigate audio playback using spotify

## 100420 
This meeting we discussed how to use WebSocket in the backend:
* The guest can not listen to the song on their own devices.
* We will import WebSocket in both the backend and the frontend.
* Just show the invite code under the username.
* Use MongoDB as our database.
* implement Search, authorization, playback, init the database before next Wednesday.


## 170420 
* We set up a mangoBD database for our project: 
* Every host have one access token.
* Once the host leave the room, playlist will be cleared.
* The host must exit current room before he create a new one.
* The host create a party by Spotify account.
* This week we gonna do these:
* The backend storage the token and create a room id, and then send back a fake playlist and the room id to the host.
* The host page shows a playlist which is from the backend's data and show the room id on the page.
* The guest uses the room id to enter the party room and show the same playlist as the host page.
* The search API in the backend. (like the Festify).

## 250420 - jobs before next meeting:
* Change fetch() to location method for auth api.
* Randomly generate a roomid.
* Build a search endpoint in the backend.
* Build a voting endpoint in the backend.
* Build an endpoint for adding a song into the playlist for a party.
* Investage WebSocket and guest page

## 020520 - jobs before next meeting:
* Complete search logic includes selecting songs and finish the appearance of search results.
* The guest can use room id to enter the room and display playlist as the host.
* Endpoints for updating playlist.
* Finish logics for playback such as next, delete, play and pause.

## 060520 - jobs before next meeting:
* Upload search selection onto the backend.
* Refine the Guest page.
* Synchronize playlist between the host page and the guest page.
* Finish playback on the host page.

## 150520 - jobs before next meeting:
* sync playlist and playback state
* sort queue by votes
* investigate the Docker
* progress bar (should do)

## 170520 - jobs before next meeting:
* Return token from backend for the playback function
* Sync play button between host and guest
* Investigate Docker stuff
* Sort the queue by votes

## 190520 - jobs before next meeting:
* Refine some UI
* Add an endpoint to provide a token for playback
* Fix bugs for search
* Finish playback

## 220520 - jobs before next meeting:
* Deploy onto google cloud service
* Fix existing bugs
* Write an introduction for GitHub page 
* write test for frontend
* refine some appearance for frontend
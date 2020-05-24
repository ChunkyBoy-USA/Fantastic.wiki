
# Backend tests

Testing on the backend was done using JEST, a javascript testing framework. Unit tests were written for the database schema and the `/party` endpoints. 
For the `/party` endpoint, a real express server was spun up at the beginning of the tests and calls were made to the server during testing. Mongo-db-memory-server was used to create an in memory Mongodb database. A new collection was populated before each test and dropped afterwards. This allowed testing of storage and retrieval from the database.

Some difficulties were encountered with using Mongo-db-memory-server for the database schema tests, so instead these tests read and write to a test database in our Mongodb Atlas cluster. The database is dropped after tests are completed.

Some endpoints, such as `/search` and `/refresh`, call the external Spotify API and require authorisation. Due to the complexity of these endpoints, they were tested manually through REST clients such as Insomnia and Postman.

# Frontend tests
Testing on the front-end was done by using the JEST, Chrome dev tool, Postman, and the IDE. 

Important redux actions were tested with JEST, these actions update a local playlist(MusicInfo) which is the most important data on the front-end. it contains URI, votes, music name, and album information for each music. 

Test code is created to ensure that after each update the reference to the playlist(MusicInfo) array is changed and other relevant attributes in the store are updated correctly.

Before using JEST, the test is mostly done by using the IDE, Chrome dev tool, and Postman. the main difficulty to test the front-end with JEST is that the coupling of code is higher than expected.
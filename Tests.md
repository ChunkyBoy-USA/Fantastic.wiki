# Frontend tests

# Backend tests

Testing on the backend was done using JEST, a javascript testing framework. Unit tests were written for the database schema and the `/party` endpoints. 
For the `/party` endpoint, a real express server was spun up at the beginning of the tests and calls were made to the server during testing. Mongo-db-memory-server was used to create an in memory Mongodb database. A new collection was populated before each test and dropped afterwards. This allowed testing of storage and retrieval from the database.

Some difficulties were encountered with using Mongo-db-memory-server for the database schema tests, so instead these tests read and write to a test database in our Mongodb Atlas cluster. The database is dropped after tests are completed.

Some endpoints, such as `/search` and `/refresh`, call the external Spotify API and require authorisation. Due to the complexity of these endpoints, they were tested manually through REST clients such as Insomnia and Postman.
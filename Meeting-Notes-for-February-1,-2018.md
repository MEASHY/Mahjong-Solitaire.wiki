## Table Of Contents

|Topics|
|------|
[Attendance](#attendance)
[Overview of the API](#overview-of-the-api)
[Victor's Advice](#victors-advice)

## Attendance

* Team Members In Attendance: Adam, Eddy, Hayden, Malcolm, Stuart, YiJi
* Other Attendees: Victor Guana (UniCog API)

## Meeting Notes - Victor Guana and the UniCog API

### Overview of the API

* There are currently different versions of the UniCog API, which is built in Flask
    * This is because there have been multiple games over the years, so there are multiple versions of the API
* To get the current API working, no matter which version we use, it may be a bit hacky to get Mahjong to work with it
    * It’s built on top of SQLite - a naive implementation
    * We would have to do some hacky implementation

[Return to Top](#table-of-contents)

### Victor's Advice

* Victor’s suggestion is to build an API by ourselves
    * The methods we will need for the API would depend on the requirements we have for the game
    * There are some things we would need by default - GET, POST, PUT, DELETE, etc.
    * We can just build a backend separate from existing ones that will fulfill our needs and we can migrate it in Sprint 4
    * Essentially, we would have 2 front ends and 1 backend
        * Phaser - game
        * Website - data / visualization of the data
* Most games are stateless and we just want to capture information
    * The API just captures and receives things to the database
    * For example, Whack-A-Mole had a very fat API call with a large JSON being transferred
* Some important things to consider for researchers would be the payload
    * The payload is when every single event in the game is collected
    * The payload is then put in a blob, a JSON object within a JSON object
    * At the end of each level we’d submit to the server the session ID, researcher ID, and other relevant information
* Validation for Player ID
    * The various versions of UniCog have and don’t have this - the current version doesn’t have player ID validation
    * This is one of the reasons we should make our own API because we can add this ourselves
        * Also, the quality of the current API is everywhere and the legacy code may cause issues for us later on
    * One implementation of the API was to use a key to send things to the API
        * There was no login system since you’d need password generation and retrieval
        * This just helped validate that you were the game and not a random person
    * For the database, we can use SQLite and Alchemy so that we don’t have to deal with SQL queries
* We will sent access to the existing API so that we can use it for reference
    * Victor will also send us some tutorials and how to package JSON objects
    * We should start by familiarizing ourselves with REST APIs
        * HTTP - the protocol that’s already there
        * CRUD
            * Create
            * Read
            * Update - we don’t really need this
            * Delete - we don’t really need this
    * We should also go into Flask
    * Use Postman to test the API
        * https://www.getpostman.com/

[Return to Top](#table-of-contents)
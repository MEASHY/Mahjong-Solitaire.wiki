## Table Of Contents

|Topics|
|------|
[Attendance](#attendance)
[About UniCog](#about-unicog)
[The Database](#the-database)
[The App Folder](#the-app-folder)

## Attendance

* Team Members In Attendance: Eddy, Hayden, Stuart, YiJi
* Other Attendees: Victor Guana (UniCog API)

## Meeting Notes - Victor Guana and the UniCog API

### About UniCog

* The current version of UniCog is a reincarnation of the previous version of Victor’s original implementation
* Victor will put us in touch with Sean, for questions on the API - it’s better to contact Sean directly since Victor will probably just email him our questions
    * He’s fairly busy though, so he’ll usually reply in a couple of days
    * We could possibly ask him how to configure Cybera

[Return to Top](#table-of-contents)

### The Database

* The database is in SQLite and there is already data in the file
    * We can view the tables and put our own data in
    * When we are deploying, we should get rid of all the data in the database and start clean
* Since they also use SQLAlchemy, we don’t have to write queries ourselves
    * There is a table for all the sessions and different game sessions - we have identifiers for each session
* Each game has a table
    * These have a one to many relationship because a session could be comprised of multiple games
        * Every time a game is finished, they push to the table and it gets linked together by the relationship later
        * It’s doubtful we will need to change this, but it’s something to consider

[Return to Top](#table-of-contents)

### The App Folder

* The app folder in UniCog is where most of the items are - there are existing files that are games
    * These are in a static folder where the game assets may go
* The main file that we use to initialize the app is __init__.py
* For creating the sessions and the endpoint APIs (Bejeweled as an example)
    * It looks for things in the JSON and if the formatting is wrong it returns error 400
    * Whack-A-Mole did not do this since it was hacky, so we can think about how we want to do this as well
* The endpoint for WordSearch took a user ID and a level
    * This was because WordSearch needed to know which boards the user had already played, so they didn’t play the same level again
    * This was to avoid memorization of the game
    * We can implement this kind of endpoint if we need it
* The views.py file is “like an API for our API” and it gets the endpoints for us
    * If we need to, we can reverse engineer this, but it was suggested that we can do this near the end to clean things up
    * For now, we can ignore this and design our endpoints and make it push data
* The api.py file is the one we will be mostly using and editing
    * When working with SQLAlchemy, we need to create a model, which is done by running a script called db create
        * This takes all the models we have and creates the tables for us
        * Alternatively, we can create entries manually and then make the models and make sure they conform
    * We should try to deploy and call the API
        * Once everything is installed, we can just call ./api.py
        * We can use Postman: https://www.getpostman.com/ to call endpoints
        * We should form a JSON in the body of the requests that contain the information we need
* For authentication (in the case of logins), we can use Flask HTTPAuth: https://flask-httpauth.readthedocs.io/en/latest/
    * The current version has no authentication - it can literally take any researcher id and player id and it will just go
        * It doesn’t even need to exist in our database
        * This means we’ll have to implement authentication

[Return to Top](#table-of-contents)
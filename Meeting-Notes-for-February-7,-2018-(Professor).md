## Table Of Contents

|Topics|
|------|
[Attendance](#attendance)
[General Feedback](#general-feedback)
[Difficulty](#difficulty)
[Back End](#back-end)

## Attendance

* Team Members In Attendance: Eddy, YiJi
* Other Attendees: Eleni (Professor)

## Meeting Notes - Feedback from Eleni

### General Feedback

* Send the assets to Christine so that they can assess them. They have a Chinese professional (probably Ken) who would like to help us with the design of the tiles.
* Is this going to be 3D? (Eleni)
    * No, we are going to make it only 2D. Malcolm is thinking about an algorithm that will allow us to make it 3D if they would like to do that later on. This will be for later implementations though.
* What layouts are there going to be?
    * We are going to create the layouts ourselves
    * We do not have to stick to rectangle layouts
* Colour intensity to indicate hints?
    * Ask Ken what he thinks about the hints and how they are indicated

[Return to Top](#table-of-contents)

### Difficulty

* We will have to clarify with the client about how this is going to be done
* Ideas for how we could vary the difficulty
    * Change the number of tiles on the board
    * Using different tiles
        * Use different sets. Eg flower, circle and bamboo would make things more easy to distinguish.
    * If we have a small board the difficulty can come from having confusing characters or characters that look similar
    * Placement (which might be difficult algorithmically)
    * We can ask Ken, which boards will be harder or not. Using his intuition on what is harder.
    * We will be creating our boards beforehand, and then getting the clients to check it
    * Confusion Matrix is something we could look into (Suggestion from Eleni)
        * Placing pairs of confusable tiles
    * Number of different types of pairs
* In the end, we came up with three variables that would help us with difficulty
    * Size
    * Number of different tiles
    * Similarity of the tiles

[Return to Top](#table-of-contents)

### Back End

* Add in anonymous ID for the researcher and the players (This is how it is currently done in the UniCog API)
    * This then goes to a session of the game
    * The database will already be existing, we can check whether the IDs already exist or not
    * We should have an administrative console that can add users, players, and view statistics
        * We do not have to worry about having anything too fancy for now. Just have sortable tables and give them the ability to export the spreadsheets themselves.
* Authentication is not needed for logging the players games
* Only the researcher will need authentication for the administrative console that was mentioned above
* **She would like an API for the communication for the tablet and the backend**
* For flask, we can look into the tutorial that is up on eclass.  But for now, we are unsure of whether or not she would like us to use the Existing API (what she thought we were going to do) or create a new API (what Victor Guana suggested).
    * An email was sent out to Victor and Elenei, reminding them to discuss about the API, and what we should be doing

[Return to Top](#table-of-contents)
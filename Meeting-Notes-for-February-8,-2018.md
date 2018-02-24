## Table Of Contents

|Topics|
|------|
[Attendance](#attendance)
[Selection and Solvability](#selection-and-solvability)
[Difficulty and Generation](#difficulty-and-generation)
[Login, Logout, and Statistics](#login-logout-and-statistics)
[UI Demo](#ui-demo-stuart)

## Attendance

* Team Members In Attendance: Adam, Eddy, Hayden, Malcolm, Stuart, YiJi
* Other Attendees: Christine, Ken

## Meeting Notes - Client

### Selection and Solvability

* Ken and Christine had some questions about selection and solvability
    * When the participant deselects, they want to deselect the wrong tile and select the other tile
        * For example, if you select 1, then 2, it would change it to just selecting 2 and deselect 1
    * Our documentation seemed to technical - we will give them a separate document for next sprint
* Tile Deselect
    * On an incorrect match, select the tile that they chose most recently
        * On the instance where we could have double counts of an error, we will keep those counts
            * Say the board has 1, 1, 2. If they choose 1-2, then they are selecting 2. Then they have to choose 1 again. This counts as a double count when the person has made a single error. This is okay.

[Return to Top](#table-of-contents)

### Difficulty and Generation

* Discussion About Difficulty
    * At every step of the game, the game should be solvable, but Mahjong itself isn’t always solvable
        * As a solution, we’re implementing **both a hint and a shuffle feature**
            * Shuffle is only available if there are no longer any available matches (AKA Game is in an unsolvable state)
* Game Generation
    * We could either know the exact layout of the game, including tile location or we can restrict tile placement and do it randomly
        * Christine and Ken opted for doing it randomly, so we will have some layouts to make it consistent while adding some difference
* Difficulty
    * We decided that we are going to go with what was discussed in our meeting with Eleni. (See Feb 7 notes with Eleni)
* Tilesets
    * We can add different tilesets later on 
        * We want to create tiles based off of what people remember from before

[Return to Top](#table-of-contents)

### Login, Logout, and Statistics

* Logging in
    * Anonymous ID for the participant and identity of the researcher
    * Researcher login needs the ID and the password
* Logging out
    * The participant is automatically logged out after the time limit is up
    * The researcher should log out
* Statistics Page
    * We will give them a sortable table with excel sheet exporting
* Timer
    * We will set it at 15 minutes as the default
        * The researcher can change the length of the time for the timer
            * This will be done on the page where we set difficulty and choose a tileset
            * This is good for demo purposes
    * The timer will only run during gameplay
    * We will have the same continue screen as whack-a-mole (which indicates the timer should start running again)
* Quitting
    * Even when we quit, keep the quit data and indicate that we have quit

[Return to Top](#table-of-contents)

### UI Demo (Stuart)

* They like how the game is set up at the beginning
* They will not need a separate notes section
* Flower tiles will be included in the tileset
    * We can make matches of tiles that look exactly the same
* Runs
    * We can’t do runs. This is acceptable since it would interfere with solvability.
* We are no longer meeting on the 13th and will met on the 22nd at 10:30am instead

[Return to Top](#table-of-contents)
## Table Of Contents

|Topics|
|------|
[Attendance](#attendance)
[Demo: Updated Login and Index Screen](#demo-updated-login-and-index-screen)
[Demo: Mahjong Lobby (Configuration Screen)](#demo-mahjong-lobby-configuration-screen)
[Demo: In Game](#demo-in-game)
[Demo: Researcher Page](#demo-researcher-page)
[Questions from Us for Client](#meeting-notes---questions-from-us-for-client)
[Final Details with Client](#meeting-notes---final-details-with-client)
[Team Meeting](#meeting-notes---team-meeting)

## Attendance

* Team Members In Attendance: Adam, Eddy, Hayden, Stuart, YiJi
* Other Attendees: Christine, Ken

## Meeting Notes - Demo for Client

### Demo: Updated Login and Index Screen

* New UI changes. The pages are now more aesthetic changes but have not really changed much functionality wise.

[Return to Top](#table-of-contents)

### Demo: Mahjong Lobby (Configuration Screen)

* The selection for the lobby is updated. You can configure most things now and they will be reflected within the game that is loaded.
* You can select tilesets
* You can select packages
* You can set time limits now

[Return to Top](#table-of-contents)

### Demo: In Game

* Shows the new quit button and the functionality that it goes with
    * This leads them back to the lobby for now. Will go back to the login screen later on
* Later on, the background will be configurable later on. Currently we only have 1 background.
* Shuffle feature. If you get stuck, the board will shuffle and make a solvable layout again.
    * We showed a developmental implementation of it, this just creates an alert and then shuffles the board
* Demo the hint buttons. Get three wrong and the hint button appears.
    * Hit the hint button and the tiles will be highlighted. Currently it is highlighted blue, but this will change later on.
    * Question from client about the Hint buttons:
        * Can the hints and shuffle be turned off?
            * No this is not a feature currently but it can be implemented
            * Later in the meeting we have come to a conclusion that they would only want to disable the Hint buttons and this should be disabled by default
            * Did not want to disable the shuffle because it may become less interactive

[Return to Top](#table-of-contents)

### Demo: Researcher Page

* Showed the client our current rendition of the researcher page with a pre generated table
* We also showed the export to csv file, where they can download an excel file to use external of the API
* Later in the meeting, it was discussed that Adam will have a filter for the participant with a certain id, then he will display all of the data corresponding to that participant and allow them to export this data

[Return to Top](#table-of-contents)

## Meeting Notes - Questions from Us for Client

**1. How is the data currently being stored right now and how would they like to view the data?**
   * _Christine has sent us a representation of what they are currently receiving from the Unicog API when the request for it_
   * _Discussed later in the meeting, they would like to generate the data so that it is one file per participant_
   * _We could store the files per game, and then group them by their sessions after_
   * _As discussed later in the meeting they would also like the following fields in the tables:_
       * _Who was the researcher for a particular session_
       * _Time for completion of each game_

**2. When a login is failed what should we do?**
   * _We confirmed with the client that we will be showing the same page but with a warning indicating that the login was unsuccessful_

**3. For the researcher who should be able to view the data?**
   * _When any researcher is logged in, they should be able to view all of the data gathered within the UniCog Application_

**4. When we remove the hints and the shuffles, we will probably go into a state where it is no longer solvable. How should we go about this?**
   * _This was addressed again later on in the meeting, and the final conclusion, as mentioned above, is that we are going to leave the shuffle feature in_

**5. Problem with Unsolvability: If there is a really big stack, if we rearrange and shuffle the tiles in the same layout, it may still become unsolvable and we may not be able to solve for this. At this point, what should we do?**
   * _We should put it into a solvable layout, if possible, or quit with an indication of how it has reached such a state_
   * _Later in the meeting, it was confirmed that they would like us to change it to a solvable layout instead of quitting_

[Return to Top](#table-of-contents)

## Meeting Notes - Final Details with Client

* Calculation of scores
    * We have decided that we will show the number of correct matches and the time elapsed by the participant
* End game
    * The clients have stated that they would like some sort of reward for when they finish a game. Possibility of having fireworks at the end?
* Deliverables
    * Due to time constraints, there are things that we may not be able to implement
        * Eleni suggested a translated UI. This will probably not happen due to the limited time and other courses the rest of us are taking.
        * Audio feedback may not be present
            * With the use of Phaser 3 which is fairly new, we may not be able to do it at this time, since there may not be any implementation of it in the new version of Phaser
* Scaling
    * It works now and there are some issues that are particular to Phaser 3 which we might not be able to fix
* Naming of layouts
    * We may want the layouts to have friendlier names, we currently have them named in a systematic way for demo purposes

[Return to Top](#table-of-contents)

## Meeting Notes - Team Meeting

* What else we need to do
    * Use cases should be updated
    * UI need to be changed and we need the mock up screens
    * Update the glossary with new terms and updated terms (Adam)
    * Check the sprint 3 issues and make sure that they are done
    * Throw all of the meeting notes onto our wiki
    * Update release plan (YiJi)
    * Score has been changed to time and correct matches at the end screen
    * API is not yet ready to receive anything from the game. We will have to start looking into this.
* Status of the login page
    * Player login is grabbing the values and making them available. We currently have no use for it though.
    * For the researcher login, it does the same thing but there is nothing in the database to compare to. So currently it is hard coded.
    * For the player login, we are not using the database. But we have to make sure that the researcher ID exists. Have to do this with the database later on.
* What did we tell Mashrura we were going to have for this sprint
    * Lobby
    * Login
    * Finishing up the game
    * Have to make sure about this in our meeting with her tomorrow
* Testing
    * We can show gifs for our tests, showing what we went through
    * Go over what we can test
        * JS files
        * Anything that is not in Phaser
            * We will have to do manual testing with Phaser
* Tiles
    * At some point we will have to delete all of the test tiles
    * Test for colour blindness again, make sure that it is good
* Issue tracker in GitHub
    * Go over the issue tracker and see what we can close

[Return to Top](#table-of-contents)
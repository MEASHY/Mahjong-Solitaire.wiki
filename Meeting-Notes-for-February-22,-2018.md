## Table Of Contents

|Topics|
|------|
[Attendance](#attendance)
[Demo: The Game](#demo-the-game)
[Demo: Game Feedback](#demo-game-feedback)
[Demo: Login and Lobby](#demo-login-and-lobby)
[Demo: Login and Lobby Feedback](#demo-login-and-lobby-feedback)
[Questions for Christine and Ken](#meeting-notes---questions-for-christine-and-ken)
[To-Dos](#to-dos)

## Attendance

* Team Members In Attendance: Eddy, Malcolm, Stuart, YiJi
* Other Attendees: Christine, Ken, Eleni (Through audio call)

## Meeting Notes - Demo for Client (Stuart)

### Demo: The Game

* Showed the sample tile sets, of which there are only 7-8 unique tiles right now, but there will be more later
* Tile selection and matching is working
* We currently only match pairs and not more because it would become unsolvable
* Showed how we made various layouts

[Return to Top](#table-of-contents)

### Demo: Game Feedback

* If the Mahjong tiles had free sides, should we be able to select the tile?
    * No, we should be able to slide the tiles entirely to the right in order to select it
* The layout is made in a way so that researchers could potentially manipulate it without having too much difficulty
    * Ideally we’d make it as simple as possible, but only if this is within the scope of the project
    * Alternatively, we could provide an instructional video, similar to what YiJi did for VirtualGym
    * We will get some UniCog videos from Christine later on
    * The layout is restricted to having about 1 million tiles per layer
* During gameplay we should have audio and visual feedback
    * A happy ding for a correct match
    * Some type of visual feedback - having the tiles stay for a bit, playing an animation, making the tiles disappear
    * We could potentially have a buzzer for incorrect matches (Ken mentioned this may be too punitive)
    * A way to mute the audio since this can be distracting to the patients
* We can make the unselectable tiles dimmed in the “beginner mode” or “easy mode”
    * Christine really liked this idea since it would help the new player get used to the game

[Return to Top](#table-of-contents)

### Demo: Login and Lobby

* Demonstrating what they can do at the game configuration screen
* Tilesets are shown to allow the researchers to change the tile sets and possibly preview what it looks like

[Return to Top](#table-of-contents)

### Demo: Login and Lobby Feedback

* There are currently three categories for difficulty based on variability points
    * Size of the layout (number of tiles)
    * Number of unique tiles
    * Amount of layers
    * Shape of the layout
* Ken suggests having packages
    * Game 1 to X is one package
    * Game X+1 to Z is another package
    * This allows us to categorize the data by packages - each package will have layouts that have been determined beforehand
    * There is no set difficulty for each package - they’ll find out later which packages are more difficult than other ones

[Return to Top](#table-of-contents)

## Meeting Notes - Questions for Christine and Ken

* Creating Accounts
    * At the moment we should do researchers and players the way we have it now
    * Eleni says that we can possibly set up a system to help them do what they want since we’re working quite quickly right now
        * Christine will think about how she wants us to do it if we decide to do this later on
    * We will assume the researcher is always inputting the correct data
        * We’ll have a list of known researcher ids and if there is an unknown person, then we will have a default ID that they can use
        * There will be a section to add researcher ID
    * There won’t be anything like this for the participants, just the researchers
* Autofill was probably done in the tablet
    * We shouldn’t have autofill anyways
* Statistics
    * We will give Christine a list of what we think they want for the research statistics and then they will tell us what we are missing and what is too much
    * UniCog stores data nicely
        * Interesting data for the researchers can be found in this table
        * We need to have something that will store well in UniCog and a parser that will extract the data we need
        * For studies, we want the CSV that will come from the parser from our UniCog table

[Return to Top](#table-of-contents)

## To-Dos

* Set up the Cybera server and then we can get feedback from our clients by having them access it remotely and playing through
    * We will only be deploying working things to Cybera, so if anything goes wrong on there they will tell us and we can fix it
* We still need to license our code
* Next meeting was set for March 13th at 12:30pm - we can update Christine and Ken on our work

[Return to Top](#table-of-contents)
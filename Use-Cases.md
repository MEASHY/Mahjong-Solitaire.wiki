## Exception Paths

|Name|Exception Path|
|---|---|
|EP1| 1. Server is down <br> 2. System redirects the player or researcher and informs them they could not connect to the server
|EP1A| 1. Player finishes or quits game <br> 2. Pushing of data fails and an error message is displayed
|EP1B| 1. Researcher logs in <br> 2. Fetching of data fails and an error message is displayed
|EP2| 1. Action taken is unavailable <br> 2. System informs the player or researcher that this action is unavailable
|EP3| 1. Login information is incorrect <br> 2. Player or researcher is redirected to the login screen with an error message indicating that there are no matching credentials
|EP4| 1. Tile is not currently selectable by the player <br> 2. Tile is not selected <br> 3. Feedback is given to indicate the tile cannot be selected
|EP5| 1. Player already has a hint or shuffle available and cannot receive another <br> 2. Player is notified of the already available hint or shuffle

## Template

|||
|---|---|
|Priority| 
|Estimated Time| 
|Triggering Event| 
|Description| 
|Participating Actors| 
|Preconditions| 
|Postconditions| 
|Normal Execution Path| 
|Exception Path| 
|Test Description| 
|Test Source| 

## Use Cases

1. [Select Mahjong Solitaire from UniCog Games](#1-select-mahjong-solitaire-from-unicog-games)
2. [Player Login](#2-player-login)
3. [Select Tileset](#3-select-tileset)
4. [Select Layout Package](#4-select-layout-package)
5. [Set Timer Duration](#5-set-timer-duration)
6. [Begin Timer](#6-begin-timer)
7. [Begin a Game of Mahjong Solitaire](#7-begin-a-game-of-mahjong-solitaire)
8. [Cancel a Game of Mahjong Solitaire](#8-cancel-a-game-of-mahjong-solitaire)
9. [Conclude a Mahjong Game](#9-conclude-a-mahjong-game)
10. [Conclude a Mahjong Session](#10-conclude-a-mahjong-session)
11. [Pause Timer](#11-pause-timer)
12. [Resume Timer](#12-resume-timer)
13. [Conclude Timer](#13-conclude-timer)
14. [Select Mahjong Tile](#14-select-mahjong-tile)
15. [De-select Mahjong Tile](#15-de-select-mahjong-tile)
16. [Correct Tile Match](#16-correct-tile-match)
17. [Incorrect Tile Match](#17-incorrect-tile-match)
18. [Notify Available Hint](#18-notify-available-hint)
19. [Give Hint](#19-give-hint)
20. [Notify Available Shuffle](#20-notify-available-shuffle)
21. [Shuffle Game](#21-shuffle-game)
22. [Display Score](#22-display-score)
23. [Researcher Login](#23-researcher-login)
24. [View Statistics](#24-view-statistics)
25. [Researcher Logout](#25-researcher-logout)
26. [Beginner Mode](#26-beginner-mode)
27. [Mute Audio](#27-mute-audio)
28. [Unmute Audio](#28-unmute-audio)
29. [Include Game Audio](#29-include-game-audio)
30. [Add Translated UI](#30-add-translated-ui)
31. [Export Data as CSV](#31-export-data-as-csv)
32. [Enable Hint](#32-enable-hint)
33. [Disable Hint](#33-disable-hint)

## 1. Select Mahjong Solitaire from UniCog Games

|||
|---|---|
|Priority| MVP
|Estimated Time| 2 hours
|Triggering Event| Researcher selects Mahjong Solitaire from UniCog Games
|Description| The researcher selects Mahjong Solitaire and is led to the game
|Participating Actors| Researcher
|Preconditions| 1. Server is available
|Postconditions| 1. Researcher is directed to Mahjong Solitaire web game
Normal Execution Path| 1. Go to UniCog games <br> 2. Select Mahjong from UniCog games selection <br> 3. Confirm selection <br> 4. System redirects to Mahjong Solitaire game
Exception Path| 1. EP1
Test Description| 1. Test to make sure that the redirection is fine with every iteration
Test Source| 

## 2. Player Login

|||
|---|---|
|Priority| MVP
|Estimated Time| 6 hours
|Triggering Event| Researcher has selected Player Login from the Welcome screen
|Description| Logs into the system and creates a game session for a player
|Participating Actors| Researcher
|Preconditions| 1. Server is available
|Postconditions| 1. Player is logged into the system and redirected to the game lobby
|Normal Execution Path| 1. Researcher enters the anonymous player ID <br> 2. Researcher enters their researcher ID <br> 3. Researcher submits the form <br> 4. System redirects to the game lobby
|Exception Path| 1. EP1 <br> 2. EP3
|Test Description| 1. Test that player credentials are validated correctly <br>2. Test that the player is moved to the game lobby
|Test Source| 

## 3. Select Tileset

|||
|---|---|
|Priority| Not necessary for MVP, just one tileset is necessary
|Estimated Time| 4 hours
|Triggering Event| Researcher selects a tileset suitable for the player
|Description| Selects a tileset for use in the Mahjong session
|Participating Actors| Researcher
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in the game lobby
|Postconditions| 1. The tileset for the session is changed
|Normal Execution Path| 1. Researcher selects a tileset <br> 2. The current Mahjong session uses the tileset selected
|Exception Path| 1. EP1
|Test Description| 1. Test that the tileset changes after selection
|Test Source| 

## 4. Select Layout Package

|||
|---|---|
|Priority| MVP
|Estimated Time| 16 hours
|Triggering Event| Researcher selects a package of tile layouts for the Player to play
|Description| The difficulty and layout of the Mahjong games are determined
|Participating Actors| Researcher
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in the game lobby
|Postconditions| 1. Game layout is selected
|Normal Execution Path| 1. Researcher selects layout package <br> 2. Layout of the Mahjong games are changed for the session
|Exception Path| 1. EP1
|Test Description| 1. Test that after selection, the layout of the Mahjong game is changed
|Test Source| 

## 5. Set Timer Duration

|||
|---|---|
|Priority| Not necessary for MVP, default timer is acceptable
|Estimated Time| 4 hours
|Triggering Event| Researcher selects the timer to change the default duration
|Description| Set the duration of the timer
|Participating Actors| Researcher
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in the game lobby
|Postconditions| 1. The timer duration is set to the new duration set by the researcher
|Normal Execution Path| 1. Researcher types in the desired length of the timer
|Exception Path| 1. EP1
|Test Description| 1. Test that the timer duration has been set the correct amount and operates correctly <br> 2. Test that the default time is 15 minutes
|Test Source| 

## 6. Begin Timer

|||
|---|---|
|Priority| MVP
|Estimated Time| 4 hours
|Triggering Event| The Player has begun their first game of Mahjong Solitaire
|Description| Begin a timer which counts down from timer duration set by the researcher before the first game ([UC5](#5-set-timer-duration))
|Participating Actors| Researcher, Player
|Preconditions| 1. Player is logged in <br> 2. Researcher has configured the difficulty and tileset <br> 3. Researcher has set the timer duration
|Postconditions| 1. An non-visible timer begins counting down
|Normal Execution Path| 1. The timer begins counting down
|Exception Path| 1. EP1
|Test Description| 1. Tests that when the player begins their first game, the timer counts down
|Test Source| 

## 7. Begin a Game of Mahjong Solitaire

|||
|---|---|
|Priority| MVP
|Estimated Time| 8 hours
|Triggering Event| Player clicks the start button
|Description| Player confirms they are ready to begin the game
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. The player is logged in <br> 3. The player has clicked the start button
|Postconditions| 1. The Mahjong Solitaire game begins
|Normal Execution Path| 1. Player clicks start button <br> 2. Game View becomes active <br> 3. Game Controller becomes active <br> 4. If timer has been paused, resume timer
|Exception Path| 1. EP1
|Test Description| 1. Test that when the player indicates to begin the game, the game begins
|Test Source| 

## 8. Cancel a Game of Mahjong Solitaire

|||
|---|---|
|Priority| MVP
|Estimated Time| 8 hours
|Triggering Event| Researcher chooses to cancel the Mahjong game
|Description| Quit the Mahjong game and mark the session data as being incomplete due to a quit
|Participating Actors| Player, Researcher
|Preconditions| 1. Player is currently playing a Mahjong game
|Postconditions| 1. Player is returned to the game lobby <br> 2. Data for the session is kept and flagged as “quit”
|Normal Execution Path| 1. Researcher clicks the quit button <br> 2. Researcher confirms that they want to quit by clicking yes
|Exception Path| 1. EP1A
|Test Description| 1. Test that the timer is rolled back to before the game began <br> 2. Test that the player is returned to the game lobby <br> 3. Test that the session data has been properly flagged as a quit game
|Test Source| 

There is currently no way for us to prevent the player from clicking the quit button. If this is not desirable, we should probably have some preventative measure from them doing so. This is mentioned in point number 17 in the sprint 1 review document.

## 9. Conclude a Mahjong Game

|||
|---|---|
|Priority| MVP
|Estimated Time| 6 hours
|Triggering Event| Player has successfully matched all tiles
|Description| Mahjong game is completed, all tiles are matched and system congratulates player
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. The player is logged in <br> 3. Player is playing a Mahjong game
|Postconditions| 1. A Mahjong game is concluded
|Normal Execution Path| 1. System ends the Mahjong game <br> 2. System redirects the player to a different screen that will display the score
|Exception Path| 1. EP1
|Test Description| 1. Test that when all tiles are matched, the game ends
|Test Source| 

## 10. Conclude a Mahjong Session

|||
|---|---|
|Priority| MVP
|Estimated Time| 8 hours
|Triggering Event| Timer has run out
|Description| The timer has elapsed and the session is ended by the system whether or not the player is done the current game of Mahjong
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is playing a Mahjong game
|Postconditions| 1. Player reaches session end screen
|Normal Execution Path| 1. Player is shown a screen saying their session has ended <br> 2. Player clicks Finish button <br> 3. System automatically logs out the user (same method as researcher logging out)
|Exception Path| 1. EP1
|Test Description| 1. Test that when the timer runs out, the session concludes properly
|Test Source| 

## 11. Pause Timer

|||
|---|---|
|Priority| MVP
|Estimated Time| 4 hours
|Triggering Event| A Mahjong game ends
|Description| At the end of a Mahjong game, pause a non-visible timer
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is logged in
|Postconditions| 1. A non-visible timer has paused in the background
|Normal Execution Path| 1. A non-visible timer has been paused
|Exception Path| N/A
|Test Description| 1. Test if the timer has paused in the background <br> 2. Test that timer will conclude session when it runs down
|Test Source| 

## 12. Resume Timer

|||
|---|---|
|Priority| MVP
|Estimated Time| 2 hours
|Triggering Event| A Mahjong game begins
|Description| At the beginning of a Mahjong game, resume a non-visible timer
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is logged in
|Postconditions| 1. A non-visible timer has resumed in the background
|Normal Execution Path| 1. A non-visible timer has been resumed
|Exception Path| N/A
|Test Description| 1. Test if the timer has resumed in the background <br> 2. Test that timer will conclude session when it runs down
|Test Source| 

## 13. Conclude Timer

|||
|---|---|
|Priority| MVP
|Estimated Time| 2 hours
|Triggering Event| Timer has run out
|Description| The set duration has elapsed and post timer events are triggered ([UC10](#10-conclude-a-mahjong-session))
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in a game
|Postconditions| 1. Post timer events are triggered ([UC10](#10-conclude-a-mahjong-session))
|Normal Execution Path| 1. Timer has run out <br> 2. System triggers concluding the Mahjong session
|Exception Path| N/A
|Test Description| 1. Test that the timer can run down completely
|Test Source| 

## 14. Select Mahjong Tile

|||
|---|---|
|Priority| MVP
|Estimated Time| 4 hours
|Triggering Event| Player selects an unselected Mahjong tile
|Description| The player selects a Mahjong tile
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is currently in a game
|Postconditions| 1. Player is notified that they have selected a tile
|Normal Execution Path| 1. Player selects a tile <br> 2. Tile is selected
|Exception Path| 1. EP4
|Test Description| 1. Test that the tile is selected after the player’s selection <br> 2. Test that the player is notified on the selection of the tile <br> 3. Test that the selection of an unselectable tile does not select it <br> 4. Test that the player is notified that they were unable to select an unselectable tile
|Test Source| 

## 15. De-select Mahjong Tile

|||
|---|---|
|Priority| MVP
|Estimated Time| 4 hours
|Triggering Event| Player selects a selected Mahjong tile
|Description| The player de-selects a Mahjong tile
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is currently in a game <br> 4. A tile was selected
|Postconditions| 1. Player is notified that they have de-selected a tile
|Normal Execution Path| 1. Tile is de-selected <br> 2. Player is notified that they have de-selected a tile
|Exception Path| 1. N/A
|Test Description| 1. Test that the already selected tile is de-selected after the player’s selection <br> 2. Test that the player is notified on the de-selection of the tile
|Test Source| 

## 16. Correct Tile Match

|||
|---|---|
|Priority| MVP
|Estimated Time| 6 hours
|Triggering Event| Player selects two matching tiles
|Description| Player selects two matching tiles and feedback is given that they are correct
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is currently in a game
|Postconditions| 1. Player is notified of a correct match <br> 2. Tiles are removed from the board
|Normal Execution Path| 1. Player selects a tile <br> 2. Player selects a second matching tile <br> 3. Player is notified of a correct match <br> 4. The tiles are removed from the gameboard
|Exception Path| N/A
|Test Description| 1. Test that the player is notified of a correct match <br> 2. Test that the tiles are removed from the gameboard 
|Test Source| 

## 17. Incorrect Tile Match

|||
|---|---|
|Priority| MVP
|Estimated Time| 6 hours
|Triggering Event| Player selects two non-matching tiles
|Description| Player selects two non-matching tiles and feedback is given that they are incorrect
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is currently in a game
|Postconditions| 1. Player is notified of an incorrect match <br> 2. First selected tile is deselected
|Normal Execution Path| 1. Player selects a tile <br> 2. Player selects a second non-matching tile <br> 3. Player is notified of an incorrect match <br> 4. First selected tile is deselected
|Exception Path| N/A
|Test Description| 1. Test that the player is notified of an incorrect match <br> 2. Test that the first selected tile is de-selected
|Test Source| 

## 18. Notify Available Hint

|||
|---|---|
|Priority| MVP
|Estimated Time| 6 hours
|Triggering Event| Player has made three consecutive failed tile selections
|Description| Player is notified they have gained access to a hint
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is currently in a game
|Postconditions| 1. Feedback regarding the available hint is given
|Normal Execution Path| 1. Player makes three consecutive failed tile selections <br> 2. Player is notified of an available hint
|Exception Path| 1. EP1 <br> 2. EP5
|Test Description| 1. Test if notification is displayed on third failed tile selection <br> 2. Test that extra hints are not given if the player chooses not to use the hint 
|Test Source| 

## 19. Give Hint

|||
|---|---|
|Priority| MVP
|Estimated Time| 6 hours
|Triggering Event| Player requests a hint
|Description| Player is shown a valid move after requesting a hint
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is currently in a game <br> 4. Player has made three consecutive failed tile selections ([UC18](#18-notify-available-hint)) <br> 5. A hint is available
|Postconditions| 1. Player is shown a valid move
|Normal Execution Path| 1. Player requests hint <br> 2. Hint is displayed
|Exception Path| 1. EP2
|Test Description| 1. Test that a valid move is given when requested <br> 2. Test that a hint is no longer available to the player immediately after giving one 
|Test Source| 

## 20. Notify Available Shuffle

|||
|---|---|
|Priority| MVP
|Estimated Time| 8 hours
|Triggering Event| Player has reached a dead game state
|Description| Player has reached a state of the game where no more moves are possible, so they are given the chance to shuffle the game
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is currently in a game
|Postconditions| 1. Feedback regarding the available game shuffle is given <br> 2. The game is locked or some other feedback is given indicating that there are no more possible matches
|Normal Execution Path| 1. Player correctly matches two tiles <br> 2. No more correct matches are possible <br> 3. Player is notified of an available shuffle
|Exception Path| 1. EP1 <br> 2. EP5
|Test Description| 1. Test if notification is displayed on reaching a dead game state <br> 2. Test that proper feedback indicating no more matches are possible is given
|Test Source| 

## 21. Shuffle Game

|||
|---|---|
|Priority| MVP
|Estimated Time| 6 hours
|Triggering Event| Player requests a game shuffle
|Description| The tiles in the game are shuffled into a new (solvable/random?) configuration after the player requests a shuffle
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is currently in a game <br> 4. Player has reached a dead game state ([UC20](#20-notify-available-shuffle)) <br> 5. A shuffle is available
|Postconditions| 1. The tiles in the game are shuffled into a new (solvable/random?) configuration
|Normal Execution Path| 1. Player requests shuffle <br> 2. Game tiles are shuffled
|Exception Path| 1. EP2
|Test Description| 1. Test that the game is shuffled when requested <br> 2. Test that a shuffle is no longer available to the user immediately after doing one
|Test Source| 

## 22. Display Score

|||
|---|---|
|Priority| MVP
|Estimated Time| 6 hours
|Triggering Event| Player has finished a game
|Description| Show the player their overall score of the game that just finished
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player has completed a game <br> 4. Game is concluded
|Postconditions| 1. Score of the previously played game is displayed on the screen
|Normal Execution Path| 1. Player finishes game <br> 2. Score is displayed on the screen
|Exception Path| 1. EP1A
|Test Description| 1. Test that when the game is completed, the correct score is displayed <br> 2. Test when the timer runs out, the correct score is displayed, for the progress in the previous game
|Test Source| 

## 23. Researcher Login

|||
|---|---|
|Priority| MVP
|Estimated Time| 10 hours
|Triggering Event| Researcher selects the Researcher Login button on the main screen
|Description| Logs a researcher into the system
|Participating Actors| Researcher
|Preconditions| 1. Server is available
|Postconditions| 1. Researcher is redirected to researcher view in the web application
|Normal Execution Path| 1. Researcher is redirected to a login page <br> 2. Researcher fills out their ID and password <br> 3. Researcher submits login form <br> 4. Researcher is redirected to the researcher view of the game
|Exception Path| 1. EP1 <br> 2. EP3
|Test Description| 1. Test that the researcher credentials are validated correctly <br> 2. Test that the researcher is redirected to the researcher view 
|Test Source| 

## 24. View Statistics

|||
|---|---|
|Priority| At least partial in MVP. A lot could potentially be done with displaying data, like nice graphics and exportation abilities, but only basic display is necessary for MVP.
|Estimated Time| 12 hours
|Triggering Event| Researcher would like to view the statistics obtained from the game data and participants
|Description| View stored information about Mahjong Solitaire sessions for researchers
|Participating Actors| Researcher
|Preconditions| 1. Server is available <br> 2. Researcher is logged in
|Postconditions| 1. Researcher is able to view various play statistics <br> 2. Statistics will most likely be in forms such as graphs, tables, plot charts etc.
|Normal Execution Path| 1. Researcher logs in <br> 2. Statistics are displayed on screen
|Exception Path| 1. EP1B
|Test Description| 1. Cross check between graphs and data inside the database <br> 2. Have a data fetch error and make sure the data fetch error is right
|Test Source| 

## 25. Researcher Logout

|||
|---|---|
|Priority| MVP
|Estimated Time| 2 hours
|Triggering Event| Researcher selects the Logout button
|Description| Logs out a researcher from the system
|Participating Actors| Researcher
|Preconditions| 1. Server is available <br> 2. Researcher is logged in
|Postconditions| 1. Researcher is logged out <br> 2. The login page is displayed on screen
|Normal Execution Path| 1. Researcher chooses to log out <br> 2. Researcher confirms selection <br> 3. System redirects researcher to the login page
|Exception Path| N/A
|Test Description| 1. Test that the researcher is successfully logged out <br> 2. Test that the researcher is successfully redirected to the login page
|Test Source| 

## 26. Beginner Mode

|||
|---|---|
|Priority| Not necessary for MVP. This is a quality of life improvement for learning the game.
|Estimated Time| 2 hours
|Triggering Event| Game begins
|Description| Dim all tiles that are not selectable by the player, in order to reduce confusion around which tiles can be selected
|Participating Actors| Researcher, Player
|Preconditions| 1. Researcher has selected beginner mode in the lobby
|Postconditions| 1. Non selectable tiles have been dimmed
|Normal Execution Path| 1. Player begins the game
|Exception Path| 1. EP2
|Test Description| 1. Test that only non selectable tiles are dimmed <br> 2. Test that tiles only dim in beginner mode
|Test Source| 

## 27. Mute Audio

|||
|---|---|
|Priority| Not necessary for MVP. This is a quality of life improvement.
|Estimated Time| 2 hours
|Triggering Event| Player clicks the mute button
|Description| All audio feedback is muted for the session
|Participating Actors| Player
|Preconditions| 1. Player has begun a game
|Postconditions| 1. All audio in the session is muted
|Normal Execution Path| 1. Player clicks the mute button <br> 2. The mute button will change to denote that audio is muted
|Exception Path| 1. EP2
|Test Description| 1. Test that all audio is muted <br> 2. Test that audio remains muted between games <br> 3. Test that the mute button changes to denote audio is muted
|Test Source| 

## 28. Unmute Audio

|||
|---|---|
|Priority| Not necessary for MVP. This is a quality of life improvement.
|Estimated Time| 2 hours
|Triggering Event| Player clicks the mute button
|Description| All audio feedback is unmuted for the session
|Participating Actors| Player
|Preconditions| 1. Player has begun a game <br> 2. The game session has been muted
|Postconditions| 1. All audio in the session is unmuted
|Normal Execution Path| 1. Player clicks the mute button <br> 2. The mute button will change to denote that audio is unmuted
|Exception Path| 1. EP2
|Test Description| 1. Test that all audio is unmuted <br> 2. Test that audio remains unmuted between games <br> 3. Test that the mute button changes to denote audio is unmuted
|Test Source| 

## 29. Include Game Audio

|||
|---|---|
|Priority| Not necessary for MVP. This is a quality of life improvement.
|Estimated Time| 8 hours
|Triggering Event| Player performs an action
|Description| Audio feedback is played for user interactions with the game
|Participating Actors| Player
|Preconditions| 1. Player has begun a game
|Postconditions| 1. Audio is played for user actions
|Normal Execution Path| 1. Player performs an action that requires audio feedback <br> 2. Audio feedback related to the action plays
|Exception Path| 1. EP1
|Test Description| 1. Test that audio is played for actions requiring it
|Test Source| 

## 30. Add Translated UI

|||
|---|---|
|Priority| Not necessary for MVP. This is a quality of life improvement.
|Estimated Time| 4 hours
|Triggering Event| Player clicks language selection button
|Description| The UI will be changed to a different language
|Participating Actors| Player
|Preconditions| 1. Player is in the game lobby
|Postconditions| 1. Text is displayed in a different language
|Normal Execution Path| 1. Player clicks the language selection button <br> 2. The text for the UI changes to a different language <br> 3. The language button changes to represent the current language choice
|Exception Path| 1. EP1 <br> 2. EP2
|Test Description| 1. Test that the language displayed changes <br> 2. Test that the language button changes to represent the displayed language
|Test Source| 

## 31. Export Data as CSV

|||
|---|---|
|Priority| Not necessary for MVP. This would make things easier for the researchers, but they can still do it without this.
|Estimated Time| 6 hours
|Triggering Event| Researcher clicks Export CSV button
|Description| Export the currently viewed data as CSV
|Participating Actors| Researcher
|Preconditions| 1. Server is available <br> 2. Researcher is logged in <br> 3. Researching is viewing data
|Postconditions| 1. CSV file is saved to the device
|Normal Execution Path| 1. Researcher clicks Export CSV button <br> 2. A CSV file is saved to the device <br> 3. Researcher is notified that the export was successful
|Exception Path| 1. EP1 <br> 2. EP2
|Test Description| 1. Test that the CSV file is saved in the correct location <br> 2. Test that the notification is given for a correct exportation
|Test Source| 

## 32. Enable Hint
|||
|---|---|
|Priority| 
|Estimated Time| 2 Hours
|Triggering Event| The researcher checks the "Enable Hint" checkbox in the  game lobby
|Description| Allow the player to receive hints during the game.
|Participating Actors| Researcher
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in Lobby
|Postconditions| The player will receive hints in during the game if they make 3 incorrect matches
|Normal Execution Path| 1. Researcher checks box to enable hints <br> 2. Hints are enabled
|Exception Path| 1. EP2
|Test Description| 
|Test Source|

## 33. Disable Hint
|||
|---|---|
|Priority| 
|Estimated Time| 2 Hours
|Triggering Event| The researcher unchecks the "Enable Hint" checkbox in the  game lobby
|Description| Do not allow the player to receive hints during the Mahjong game
|Participating Actors| Researcher
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in Lobby
|Postconditions| The player will not receive hints in during the game
|Normal Execution Path| 1. Researcher unchecks box to enable hints <br> 2. Hints are disabled
|Exception Path| 1. EP2
|Test Description|
|Test Source| 
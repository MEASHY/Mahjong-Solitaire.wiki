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

|Number|Name|
|---|---|
|UC2| [Player Login](#2-player-login)
|UC3| [Select Tileset](#3-select-tileset)
|UC4| [Select Layout Package](#4-select-layout-package)
|UC5| [Set Timer Duration](#5-set-timer-duration)
|UC6| [Begin Timer](#6-begin-timer)
|UC7| [Begin a Game of Mahjong Solitaire](#7-begin-a-game-of-mahjong-solitaire)
|UC8| [Cancel a Game of Mahjong Solitaire](#8-cancel-a-game-of-mahjong-solitaire)
|UC9| [Conclude a Mahjong Game](#9-conclude-a-mahjong-game)
|UC10| [Conclude a Mahjong Session](#10-conclude-a-mahjong-session)
|UC11| [Pause Timer](#11-pause-timer)
|UC12| [Resume Timer](#12-resume-timer)
|UC13| [Conclude Timer](#13-conclude-timer)
|UC14| [Select Mahjong Tile](#14-select-mahjong-tile)
|UC15| [De-select Mahjong Tile](#15-de-select-mahjong-tile)
|UC16| [Correct Tile Match](#16-correct-tile-match)
|UC17| [Incorrect Tile Match](#17-incorrect-tile-match)
|UC18| [Notify Available Hint](#18-notify-available-hint)
|UC19| [Give Hint](#19-give-hint)
|UC20| [Notify Available Shuffle](#20-notify-available-shuffle)
|UC21| [Shuffle Game](#21-shuffle-game)
|UC22| [Display Score](#22-display-score)
|UC23| [Researcher Login](#23-researcher-login)
|UC24| [View Statistics](#24-view-statistics)
|UC25| [Researcher Logout](#25-researcher-logout)
|UC26| [Enable Beginner Mode](#26-enable-beginner-mode)
|UC27| [Mute Audio](#27-mute-audio)
|UC28| [Unmute Audio](#28-unmute-audio)
|UC29| [Play Game Audio](#29-play-game-audio)
|UC31| [Export Data as CSV](#31-export-data-as-csv)
|UC32| [Select Layout](#32-select-layout)
|UC33| [Select Game Theme](#33-select-game-theme)
|UC34| [Enable Hints](#34-enable-hints)
|UC35| [Add New Layout](#35-add-new-layout)
|UC36| [Begin a Practice Game of Mahjong Solitaire](#36-begin-a-practice-game-of-mahjong-solitaire)

## Unimplemented Use Cases

|Number|Name|
|---|---|
|UC1| [Select Mahjong Solitaire from UniCog Games](#1-select-mahjong-solitaire-from-unicog-games)
|UC30| [Select UI Language](#30-select-ui-language)

&nbsp;

## 2. Player Login

|||
|---|---|
|Priority| MVP
|Estimated Time| 6 hours
|Triggering Event| Researcher selects the Player Login button on the Main Page
|Description| Logs into the system and creates a game session for a Player
|Participating Actors| Researcher
|Preconditions| 1. Server is available
|Postconditions| 1. Player is logged into the system and redirected to the Game Lobby
|Normal Execution Path| 1. Researcher enters the anonymous player ID <br> 2. Researcher enters their researcher ID, or selects the generic ID option <br> 3. Researcher clicks the Login button <br> 4. System redirects to the Game Lobby
|Exception Path| 1. EP1 <br> 2. EP3
|Test Description| 1. Test that Player credentials are validated correctly <br> 2. Test that the player is moved to the Game Lobby
|Test Source| N/A

## 3. Select Tileset

|||
|---|---|
|Priority| Not necessary for MVP. Just one tileset is necessary.
|Estimated Time| 4 hours
|Triggering Event| Researcher optionally selects a different tileset
|Description| While the first available tileset will be selected by default, the researcher can optionally select a different tileset to better suit the player
|Participating Actors| Researcher
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in the Game Lobby
|Postconditions| 1. The tileset for the session is changed
|Normal Execution Path| 1. Researcher selects a different tileset <br> 2. The current Mahjong session uses the newly selected tileset
|Exception Path| 1. EP1
|Test Description| 1. Test that the tileset changes after selection
|Test Source| [Manual Tests](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Tileset-Selection)

## 4. Select Layout Package

|||
|---|---|
|Priority| MVP
|Estimated Time| 16 hours
|Triggering Event| Researcher optionally selects a different package of tile layouts to choose from
|Description| While the first available layout package will be selected by default, the researcher can optionally select a different layout package to change the selection of available layouts
|Participating Actors| Researcher
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in the Game Lobby
|Postconditions| 1. A new selection of tile layouts is available to choose from <br> 2. The first layout in the package is selected by default, and will be the chosen layout should the researcher start the game
|Normal Execution Path| 1. Researcher selects a different layout package <br> 2. Selection of layouts to choose from has changed to the newly selected package's layouts
|Exception Path| 1. EP1
|Test Description| 1. Test that after selection the available layouts to choose from changes <br> 2. Test that after selection and immediately clicking the Start Game button that the selected layout is the first layout from the selected package
|Test Source| [Manual Tests](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Package-Selection)

## 5. Set Timer Duration

|||
|---|---|
|Priority| Not necessary for MVP. Just having a default timer duration is acceptable.
|Estimated Time| 4 hours
|Triggering Event| Researcher optionally changes the duration of the timer
|Description| While the duration of the timer (that counts down to the end of the game session) is set to 15 minutes by default, the researcher can optionally set the duration of the timer to another value
|Participating Actors| Researcher
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in the Game Lobby
|Postconditions| 1. The timer duration is set to the new duration set by the researcher
|Normal Execution Path| 1. Researcher types in the desired duration of the timer
|Exception Path| 1. EP1
|Test Description| 1. Test that the timer duration has been set to the correct amount <br> 2. Test that the timer duration cannot be changed in successive returns to the Game Lobby in the same game session
|Test Source| [Manual Tests](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Timer,-Practice-Game,-Quitting-a-Game,-and-Finishing-a-Game-with-Score)

## 6. Begin Timer

|||
|---|---|
|Priority| MVP
|Estimated Time| 4 hours
|Triggering Event| Player has clicked the Start Game button for the first time in the current game session
|Description| Begin a timer which counts down from a timer duration, optionally changed by the researcher before the first game ([UC5](#5-set-timer-duration))
|Participating Actors| Researcher, Player
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in the Game Lobby
|Postconditions| 1. An non-visible timer begins counting down
|Normal Execution Path| 1. Researcher optionally changes the timer duration <br> 2. Player clicks the Start Game button <br> 3. The timer begins counting down
|Exception Path| 1. EP1
|Test Description| 1. Tests that when the first game in a session begins, the timer counts down
|Test Source| [Manual Tests](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Timer,-Practice-Game,-Quitting-a-Game,-and-Finishing-a-Game-with-Score)

## 7. Begin a Game of Mahjong Solitaire

|||
|---|---|
|Priority| MVP
|Estimated Time| 8 hours
|Triggering Event| Player clicks the Start Game button
|Description| Player confirms they are ready to begin the game
|Participating Actors| Researcher, Player
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in the Game Lobby <br> 4. Researcher has optionally configured any number of settings for the game session ([UC3](#3-select-tileset), [UC4](#4-select-layout-package), [UC5](#5-set-timer-duration), [UC26](#26-enable-beginner-mode), [UC30](#30-select-ui-language), [UC32](#32-select-layout), [UC33](#33-select-game-theme), [UC34](#34-enable-hints))
|Postconditions| 1. The Mahjong Solitaire game begins <br> 2. A game session timer is begun if it is the first game in the session ([UC6](#6-begin-timer)), otherwise the timer is resumed from whatever time it was paused at ([UC12](#12-resume-timer))
|Normal Execution Path| 1. Player clicks the Start Game button <br> 2. Game View becomes active <br> 3. Game Controller becomes active
|Exception Path| 1. EP1
|Test Description| 1. Test that clicking the Start Game button begins a game with all of the correct settings
|Test Source| [Manual Tests](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Starting-a-Game,-Tile-Selections,-and-Matches)

## 8. Cancel a Game of Mahjong Solitaire

|||
|---|---|
|Priority| MVP
|Estimated Time| 8 hours
|Triggering Event| Researcher chooses to cancel the Mahjong game
|Description| Quit the Mahjong game and mark the session data as being incomplete due to a quit
|Participating Actors| Researcher, Player
|Preconditions| 1. Player is currently playing a Mahjong game
|Postconditions| 1. Player is returned to the Game Lobby <br> 2. Data for the session is kept and flagged as “quit” <br> 3. The game session timer is paused ([UC11](#11-pause-timer))
|Normal Execution Path| 1. Researcher clicks the Pause button <br> 2. Researcher confirms that they want to quit by clicking Quit
|Exception Path| 1. EP1A
|Test Description| 1. Test that the player is returned to the Game Lobby <br> 2. Test that the session data has been properly flagged as a quit game <br> 3. Test that the game session timer has been paused
|Test Source| [Manual Tests](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Timer,-Practice-Game,-Quitting-a-Game,-and-Finishing-a-Game-with-Score)

## 9. Conclude a Mahjong Game

|||
|---|---|
|Priority| MVP
|Estimated Time| 6 hours
|Triggering Event| Player has successfully matched all tiles
|Description| Mahjong game is completed, all tiles are matched, and system congratulates Player and displays their score ([UC22](#22-display-score))
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is playing a Mahjong game
|Postconditions| 1. A Mahjong game is concluded <br> 2. Player is returned to the Game Lobby <br> 3. The game session timer is paused ([UC11](#11-pause-timer))
|Normal Execution Path| 1. Player makes the last remaining match in a game <br> 2. System redirects the player to a different screen that will display the score
|Exception Path| 1. EP1
|Test Description| 1. Test that when all tiles are matched, the game ends <br> 2. Test that the session data is properly stored <br> 3. Test that the game session timer has been paused
|Test Source| [Manual Tests](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Timer,-Practice-Game,-Quitting-a-Game,-and-Finishing-a-Game-with-Score)

## 10. Conclude a Mahjong Session

|||
|---|---|
|Priority| MVP
|Estimated Time| 8 hours
|Triggering Event| Game session timer has run out
|Description| The timer has elapsed and the session is ended by the system whether or not the player is done the current game of Mahjong
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is playing a Mahjong game
|Postconditions| 1. Player reaches session end screen with button to continue <br> 2. Player is redirected to the Player Login page
|Normal Execution Path| 1. Game session timer runs out ([UC13](#13-conclude-timer)) <br> 2. Player is shown a screen saying their session has ended <br> 3. Player clicks Continue button and is redirected to the Player Login page
|Exception Path| 1. EP1
|Test Description| 1. Test that when the timer runs out, the session concludes properly
|Test Source| [Manual Tests](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Session-Ending)

## 11. Pause Timer

|||
|---|---|
|Priority| MVP
|Estimated Time| 4 hours
|Triggering Event| A Mahjong game ends
|Description| At the end of a Mahjong game, pause a non-visible timer
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in a game
|Postconditions| 1. A non-visible timer has paused in the background
|Normal Execution Path| 1. A non-visible timer has been paused
|Exception Path| N/A
|Test Description| 1. Test if the timer has paused in the background
|Test Source| [Manual Tests](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Timer,-Practice-Game,-Quitting-a-Game,-and-Finishing-a-Game-with-Score)

## 12. Resume Timer

|||
|---|---|
|Priority| MVP
|Estimated Time| 2 hours
|Triggering Event| A Mahjong game begins
|Description| At the beginning of a Mahjong game, resume a non-visible timer
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in the Game Lobby
|Postconditions| 1. A non-visible timer has resumed in the background
|Normal Execution Path| 1. A non-visible timer has been resumed
|Exception Path| N/A
|Test Description| 1. Test if the timer has resumed in the background
|Test Source| [Manual Tests](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Timer,-Practice-Game,-Quitting-a-Game,-and-Finishing-a-Game-with-Score)

## 13. Conclude Timer

|||
|---|---|
|Priority| MVP
|Estimated Time| 2 hours
|Triggering Event| Timer has run out
|Description| The set duration has elapsed and post timer events are triggered ([UC10](#10-conclude-a-mahjong-session))
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in a game
|Postconditions| 1. Post timer events are triggered
|Normal Execution Path| 1. Timer has run out <br> 2. System triggers concluding the Mahjong session
|Exception Path| N/A
|Test Description| 1. Test that the timer can run down completely
|Test Source| [Manual Tests](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Session-Ending)

## 14. Select Mahjong Tile

|||
|---|---|
|Priority| MVP
|Estimated Time| 4 hours
|Triggering Event| Player selects an unselected Mahjong tile
|Description| The player selects a Mahjong tile
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in a game
|Postconditions| 1. Player is notified that they have selected a tile
|Normal Execution Path| 1. Player selects a tile <br> 2. Tile is selected
|Exception Path| 1. EP4
|Test Description| 1. Test that the tile is selected after the player’s selection <br> 2. Test that the player is notified on the selection of the tile <br> 3. Test that the selection of an unselectable tile does not select it
|Test Source| [Manual Tests](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Starting-a-Game,-Tile-Selections,-and-Matches)

## 15. De-select Mahjong Tile

|||
|---|---|
|Priority| MVP
|Estimated Time| 4 hours
|Triggering Event| Player selects a selected Mahjong tile
|Description| The player de-selects a Mahjong tile
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in a game <br> 4. A tile was selected
|Postconditions| 1. Player is notified that they have de-selected a tile
|Normal Execution Path| 1. Tile is de-selected <br> 2. Player is notified that they have de-selected a tile
|Exception Path| 1. N/A
|Test Description| 1. Test that the already selected tile is de-selected after the player’s selection <br> 2. Test that the player is notified on the de-selection of the tile
|Test Source| [Manual Tests](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Starting-a-Game,-Tile-Selections,-and-Matches)

## 16. Correct Tile Match

|||
|---|---|
|Priority| MVP
|Estimated Time| 6 hours
|Triggering Event| Player selects two matching tiles
|Description| Player selects two matching tiles and feedback is given that they are correct
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in a game
|Postconditions| 1. Player is notified of a correct match <br> 2. Tiles are removed from the board
|Normal Execution Path| 1. Player selects a tile <br> 2. Player selects a second matching tile <br> 3. Player is notified of a correct match <br> 4. The tiles are removed from the gameboard
|Exception Path| N/A
|Test Description| 1. Test that the player is notified of a correct match <br> 2. Test that the tiles are removed from the gameboard 
|Test Source| [Manual Tests](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Starting-a-Game,-Tile-Selections,-and-Matches)

## 17. Incorrect Tile Match

|||
|---|---|
|Priority| MVP
|Estimated Time| 6 hours
|Triggering Event| Player selects two non-matching tiles
|Description| Player selects two non-matching tiles and feedback is given that they are incorrect
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in a game
|Postconditions| 1. Player is notified of an incorrect match <br> 2. First selected tile is deselected
|Normal Execution Path| 1. Player selects a tile <br> 2. Player selects a second non-matching tile <br> 3. Player is notified of an incorrect match <br> 4. First selected tile is deselected
|Exception Path| N/A
|Test Description| 1. Test that the player is notified of an incorrect match <br> 2. Test that the first selected tile is de-selected
|Test Source| [Manual Tests](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Starting-a-Game,-Tile-Selections,-and-Matches)

## 18. Notify Available Hint

|||
|---|---|
|Priority| MVP
|Estimated Time| 6 hours
|Triggering Event| Player has made three consecutive failed tile matches
|Description| Player is notified they have gained access to a hint
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in a game
|Postconditions| 1. Feedback regarding the available hint is given
|Normal Execution Path| 1. Player makes three consecutive failed tile matches <br> 2. Player is notified of an available hint
|Exception Path| 1. EP1 <br> 2. EP5
|Test Description| 1. Test if notification is displayed on third failed tile matches <br> 2. Test that extra hints are not given if the player chooses not to use the hint 
|Test Source| [Manual Tests](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Hints)

## 19. Give Hint

|||
|---|---|
|Priority| MVP
|Estimated Time| 6 hours
|Triggering Event| Player requests a hint
|Description| Player is shown a valid move after requesting a hint
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in a game <br> 4. Player has made three consecutive failed tile matches ([UC18](#18-notify-available-hint)) <br> 5. A hint is available
|Postconditions| 1. Player is shown a valid move
|Normal Execution Path| 1. Player requests hint <br> 2. Hint is displayed
|Exception Path| 1. EP2
|Test Description| 1. Test that a valid move is given when requested <br> 2. Test that a hint is no longer available to the player immediately after giving one 
|Test Source| [Manual Tests](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Hints)

## 20. Notify Available Shuffle

|||
|---|---|
|Priority| MVP
|Estimated Time| 8 hours
|Triggering Event| Player has reached a dead game state
|Description| Player has reached a state of the game where no more moves are possible, so they are given the chance to shuffle the game
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in a game
|Postconditions| 1. Feedback regarding the available game shuffle is given <br> 2. The game is locked or some other feedback is given indicating that there are no more possible matches
|Normal Execution Path| 1. Player correctly matches two tiles <br> 2. No more correct matches are possible <br> 3. Player is notified of an available shuffle
|Exception Path| 1. EP1 <br> 2. EP5
|Test Description| 1. Test if notification is displayed on reaching a dead game state <br> 2. Test that proper feedback indicating no more matches are possible is given
|Test Source| [Manual Tests](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Shuffle)

## 21. Shuffle Game

|||
|---|---|
|Priority| MVP
|Estimated Time| 6 hours
|Triggering Event| Player requests a game shuffle
|Description| The tiles in the game are shuffled into a new solvable configuration after the player requests a shuffle
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in a game <br> 4. Player has reached a dead game state ([UC20](#20-notify-available-shuffle)) <br> 5. A shuffle is available
|Postconditions| 1. The tiles in the game are shuffled into a new solvable configuration
|Normal Execution Path| 1. Player requests shuffle <br> 2. Game tiles are shuffled
|Exception Path| 1. EP2
|Test Description| 1. Test that the game is shuffled when requested <br> 2. Test that a shuffle is no longer available to the user immediately after doing one
|Test Source| [Manual Tests](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Shuffle)

## 22. Display Score

|||
|---|---|
|Priority| MVP
|Estimated Time| 6 hours
|Triggering Event| A game concludes through the player making every match or the game session timer running out
|Description| Show the player their overall score of the game that just finished
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in a game
|Postconditions| 1. Score of the previously played game is displayed on the screen
|Normal Execution Path| 1. Player finishes game or game session timer runs out <br> 2. Score is displayed on the screen
|Exception Path| 1. EP1A
|Test Description| 1. Test that when the game is completed the correct score is displayed <br> 2. Test that when the timer runs out the correct score is displayed
|Test Source| [Manual Tests](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Timer,-Practice-Game,-Quitting-a-Game,-and-Finishing-a-Game-with-Score)

## 23. Researcher Login

|||
|---|---|
|Priority| MVP
|Estimated Time| 10 hours
|Triggering Event| Researcher selects the Researcher Login button on the Main Page
|Description| Logs a researcher into the system
|Participating Actors| Researcher
|Preconditions| 1. Server is available
|Postconditions| 1. Researcher is redirected to Statistics View in the web application
|Normal Execution Path| 1. Researcher fills out their ID and password <br> 2. Researcher clicks the Login button <br> 3. Researcher is redirected to the Statistics View of the game
|Exception Path| 1. EP1 <br> 2. EP3
|Test Description| 1. Test that the researcher credentials are validated correctly <br> 2. Test that the researcher is redirected to the Statistics View
|Test Source| N/A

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
|Test Source| N/A

## 25. Researcher Logout

|||
|---|---|
|Priority| MVP
|Estimated Time| 2 hours
|Triggering Event| Researcher selects the Logout button
|Description| Logs out a researcher from the system
|Participating Actors| Researcher
|Preconditions| 1. Server is available <br> 2. Researcher is logged in
|Postconditions| 1. Researcher is logged out <br> 2. Researcher is redirected to the Main Page
|Normal Execution Path| 1. Researcher clicks Logout button <br> 2. System redirects Researcher to the Main Page
|Exception Path| N/A
|Test Description| 1. Test that the researcher is successfully logged out <br> 2. Test that the researcher is successfully redirected to the Main Page
|Test Source| N/A

## 26. Enable Beginner Mode

|||
|---|---|
|Priority| Not necessary for MVP. This is a quality of life improvement for learning the game.
|Estimated Time| 2 hours
|Triggering Event| Researcher optionally selects Beginner Mode in the Game Lobby
|Description| Dim all tiles that are not selectable by the player, in order to reduce confusion around which tiles can be selected
|Participating Actors| Researcher
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in the Game Lobby
|Postconditions| 1. When a game is started non-selectable tiles have been dimmed
|Normal Execution Path| 1. Researcher selects Beginner Mode in the Game Lobby <br> 2. When a game is started it is in Beginner Mode
|Exception Path| 1. EP2
|Test Description| 1. Test that only non-selectable tiles are dimmed <br> 2. Test that tiles only dim in Beginner Mode
|Test Source| [Manual Tests](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Beginner-Mode)

## 27. Mute Audio

|||
|---|---|
|Priority| Not necessary for MVP. This is a quality of life improvement.
|Estimated Time| 2 hours
|Triggering Event| Player clicks the Mute button
|Description| All audio feedback is muted for the session
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in a game
|Postconditions| 1. All audio in the session is muted
|Normal Execution Path| 1. Player clicks the Mute button <br> 2. The Mute button will change to denote that audio is muted
|Exception Path| 1. EP2
|Test Description| 1. Test that all audio is muted <br> 2. Test that audio remains muted between games <br> 3. Test that the Mute button changes to denote audio is muted
|Test Source| [Manual Tests](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Audio-and-Mute)

## 28. Unmute Audio

|||
|---|---|
|Priority| Not necessary for MVP. This is a quality of life improvement.
|Estimated Time| 2 hours
|Triggering Event| Player clicks the Mute button
|Description| All audio feedback is unmuted for the session
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in a game <br> 4. The game session has been muted
|Postconditions| 1. All audio in the session is unmuted
|Normal Execution Path| 1. Player clicks the Mute button <br> 2. The Mute button will change to denote that audio is unmuted
|Exception Path| 1. EP2
|Test Description| 1. Test that all audio is unmuted <br> 2. Test that audio remains unmuted between games <br> 3. Test that the Mute button changes to denote audio is unmuted
|Test Source| [Manual Tests](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Audio-and-Mute)

## 29. Play Game Audio

|||
|---|---|
|Priority| Not necessary for MVP. This is a quality of life improvement.
|Estimated Time| 8 hours
|Triggering Event| Player performs an action
|Description| Audio feedback is played for user interactions with the game
|Participating Actors| Player
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in a game
|Postconditions| 1. Audio is played for user actions
|Normal Execution Path| 1. Player performs an action that requires audio feedback <br> 2. Audio feedback related to the action plays
|Exception Path| 1. EP1
|Test Description| 1. Test that audio is played for actions requiring it
|Test Source| [Manual Tests](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Audio-and-Mute)

## 31. Export Data as CSV

|||
|---|---|
|Priority| Not necessary for MVP. This would make things easier for the researchers, but they can still do it without this.
|Estimated Time| 6 hours
|Triggering Event| Researcher clicks Export to Excel button
|Description| Export the currently viewed data as CSV
|Participating Actors| Researcher
|Preconditions| 1. Server is available <br> 2. Researcher is logged in <br> 3. Researching is viewing data
|Postconditions| 1. CSV file is saved to the device
|Normal Execution Path| 1. Researcher clicks Export to Excel button <br> 2. A CSV file is saved to the device <br> 3. Researcher is notified that the export was successful
|Exception Path| 1. EP1 <br> 2. EP2
|Test Description| 1. Test that the CSV file is saved in the correct location
|Test Source| N/A

## 32. Select Layout

|||
|---|---|
|Priority| MVP
|Estimated Time| 4 hours
|Triggering Event| Researcher optionally selects a different layout
|Description| While the first available layout will be selected by default, the researcher can optionally select a different layout
|Participating Actors| Researcher
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in the Game Lobby
|Postconditions| The layout for the session is changed
|Normal Execution Path| 1. Researcher selects a different layout <br> 2. The current Mahjong session uses the newly selected layout
|Exception Path| 1. EP1
|Test Description| 1. Test that the layout changes after selection
|Test Source| [Manual Tests](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Layout-Selection)

## 33. Select Game Theme

|||
|---|---|
|Priority| Not necessary for MVP. Only one game theme is needed for MVP.
|Estimated Time| 4 hours
|Triggering Event| Researcher optionally selects a different game theme
|Description| While the first available game theme will be selected by default, the researcher can optionally select a different game theme to better suit the player
|Participating Actors| Researcher
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in the Game Lobby
|Postconditions| 1. The game theme for the session is changed
|Normal Execution Path| 1. Researcher selects a different game theme <br> 2. The current Mahjong session uses the newly selected game theme
|Exception Path| 1. EP1
|Test Description| 1. Test that the game theme changes after selection
|Test Source| [Manual Tests](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Theme-Selection)

## 34. Enable Hints

|||
|---|---|
|Priority| MVP
|Estimated Time| 2 hours
|Triggering Event| Researcher optionally selects Enable Hints in the Game Lobby
|Description| Allow the player to receive hints during the game
|Participating Actors| Researcher
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in the Game Lobby
|Postconditions| 1. When a game is started hints are enabled ([UC18](#18-notify-available-hint))
|Normal Execution Path| 1. Researcher selects Enable Hints in the Game Lobby <br> 2. When a game is started hints are enabled
|Exception Path| 1. EP2
|Test Description| 1. Test that hints are offered when enabled <br> 2. Test that hints are not offered when not enabled
|Test Source| [Manual Tests](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Hints)

## 35. Add New Layout

|||
|---|---|
|Priority| Not necessary for MVP. This is above and beyond what the client asked for.
|Estimated Time| 8 hours
|Triggering Event| Researcher selects 'Layout Studio' on Main Page
|Description| Allow the researcher to add an additional layout to the game
|Participating Actors| Researcher
|Preconditions| 1. Server is available <br> 2. Researcher is on Main Page
|Postconditions| 1. New layout is available for use
|Normal Execution Path| 1. Researcher selects 'Layout Studio' <br> 2. Researcher chooses dimensions and number of child tiles for the new layout <br> 3. Researcher lays out tiles in desired formation <br> 4. Researcher optionally selects Toggle View at any point to see what the layout looks like <br> 5. Researcher selects Save and fills out form <br> 6. Layout file is saved for further use
|Exception Path| 1. EP1 <br> 2. EP2
|Test Description| 1. Test that the layout is saved to the correct location <br> 2. Test that the layout of tiles is correct
|Test Source| N/A

## 36. Begin a Practice Game of Mahjong Solitaire

|||
|---|---|
|Priority| Not necessary for MVP. A nice, small feature, but hardly important.
|Estimated Time| 2 hours
|Triggering Event| Player clicks the Practice Game button
|Description| Player confirms they wish to play a practice game
|Participating Actors| Researcher, Player
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in the Game Lobby <br> 4. Researcher has optionally configured any number of settings for the game session ([UC3](#3-select-tileset), [UC4](#4-select-layout-package), [UC5](#5-set-timer-duration), [UC26](#26-enable-beginner-mode), [UC30](#30-select-ui-language), [UC32](#32-select-layout), [UC33](#33-select-game-theme), [UC34](#34-enable-hints))
|Postconditions| 1. The Mahjong Solitaire practice game begins <br> 2. The game session timer does not start, and does not advance if already started.
|Normal Execution Path| 1. Player clicks the Practice Game button <br> 2. Game View becomes active <br> 3. Game Controller becomes active
|Exception Path| 1. EP1
|Test Description| 1. Test that clicking the Practice Game button begins a game with all of the correct settings <br> 2. Test that the timer does not elapse during the game <br> 3. Test that stats are not sent to the server at the game's conclusion
|Test Source| [Manual Tests](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Timer,-Practice-Game,-Quitting-a-Game,-and-Finishing-a-Game-with-Score)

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
Test Source| N/A

## 30. Select UI Language

|||
|---|---|
|Priority| Not necessary for MVP. This is a quality of life improvement.
|Estimated Time| 4 hours
|Triggering Event| Researcher optionally clicks Language Selection button
|Description| The UI will be changed to a different language
|Participating Actors| Researcher
|Preconditions| 1. Server is available <br> 2. Player is logged in <br> 3. Player is in the Game Lobby
|Postconditions| 1. Text is displayed in a different language
|Normal Execution Path| 1. Researcher clicks the Language Selection button <br> 2. The text for the UI changes to a different language <br> 3. The Language Selection button changes to represent the current language choice
|Exception Path| 1. EP1 <br> 2. EP2
|Test Description| 1. Test that the language displayed changes <br> 2. Test that the Language Selection button changes to represent the displayed language
|Test Source| N/A
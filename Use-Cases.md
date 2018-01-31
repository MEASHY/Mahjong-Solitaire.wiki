## Exception Paths
<table>
	<tr>
		<th align="left">Name</th><th align="left">Exception Path</th>
	</tr>

<tr>
	<td>EP1</td>
	<td>1. Server is down <br>2. System redirects the player or researcher and informs them they could not connect to the server</td>
</tr>

<tr>
	<td>EP2</td>
	<td>1. Action taken is unavailable <br>2. System informs the player or researcher that this action is unavailable</td>
</tr>
</table>

## Template

|||
|---|---|
|Triggering Event| 
|Description| 
|Participating Actors| 
|Preconditions| 
|Postconditions| 
|Input| 
|Output| 
|Normal Execution Path| 
|Exception Path| 
|Test Description| 
|Test Source| 

## Use Cases

1. [Select Mahjong Solitaire from UniCog Games](#1-select-mahjong-solitaire-from-unicog-games)
2. [Player Login](#2-player-login)
3. [Select Tileset](#3-select-tileset)
4. [Select Difficulty Level](#4-select-difficulty-level)
5. [Begin A Game of Mahjong Solitaire](#5-begin-a-game-of-mahjong-solitaire)
6. [Cancel A Game of Mahjong Solitaire](#6-cancel-a-game-of-mahjong-solitaire)
7. [Pause Timer](#7-pause-timer)
8. [Resume Timer](#8-resume-timer)
9. [Select Mahjong Tile](#9-select-mahjong-tile)
10. [De-select Mahjong Tile](#10-de-select-mahjong-tile)
11. [Correct Tile Match](#11-correct-tile-match)
12. [Incorrect Tile Match](#12-incorrect-tile-match)
13. [Notify Available Hint](#13-notify-available-hint)
14. [Give Hint](#14-give-hint)
15. [Display Score](#15-display-score)
16. [Researcher Login](#16-researcher-login)
17. [View Statistics](#17-view-statistics)

## 1. Select Mahjong Solitaire from UniCog Games

|||
|---|---|
|Triggering Event| Researcher decides to use Mahjong Solitaire
|Description| The researcher selects Mahjong Solitaire and is led to the game
|Participating Actors| Researcher
|Preconditions| 1. Server is available
|Postconditions| 1. Researcher is directed to Mahjong Solitaire web game
|Input| Researcher selects Mahjong Solitaire from the UniCog games list and confirms selection
|Output| Researcher is redirected to the Mahjong Solitaire web game
Normal Execution Path| 1. Go to UniCog games <br>2. Select Mahjong from UniCog games selection <br>3. Confirm selection <br>4. System redirects to Mahjong Solitaire game
Exception Path| 1. EP1
Test Description| 1. Test to make sure that the redirection is fine with every iteration
Test Source| 

## 2. Player Login

|||
|---|---|
|Triggering Event| Researcher has selected Mahjong Solitaire in UniCog game set
|Description| Logs a player into the system and creates a game session
|Participating Actors| Player, Researcher
|Preconditions| 1. Server is available
|Postconditions| 1. Player is logged into the system and redirected to the game lobby
|Input| Player and researcher fill out their respective portions of the login form and submit it
|Output| Player is redirected to the game lobby
|Normal Execution Path| 1. Player fills out their portion of the login form <br>2. Researcher fills out their portion of the login form <br>3. Player submits the form <br>4. System redirects the player to the game lobby
|Exception Path| 1. Login incorrect <br>&emsp;a. Login information is incorrect <br>&emsp;b. Player is redirected to the login screen with an error indicating that there are no matching credentials <br>2. EP1
|Test Description| 1. Test that player credentials are validated correctly <br>2. Test that the player is moved to the game lobby
|Test Source| 

## 3. Select Tileset

|||
|---|---|
|Triggering Event| Researcher selects a tileset suitable for the player
|Description| Selects a tileset for use in the Mahjong session
|Participating Actors| Researcher
|Preconditions| 1. Server is available <br>2. Player is logged in <br>3. Player is in the game lobby
|Postconditions| 1. The tileset for the session is changed
|Input| Researcher selects a tileset
|Output| The tileset for the session is changed
|Normal Execution Path| 1. Researcher selects a tileset <br>2. The rest of the Mahjong session uses the tileset selected
|Exception Path| 1. EP1
|Test Description| 1. Test that the tileset changes after selection
|Test Source| 

## 4. Select Difficulty Level

|||
|---|---|
|Triggering Event| Researcher selects an appropriate difficulty level for the player
|Description| The difficulty of the Mahjong game is determined
|Participating Actors| Researcher
|Preconditions| 1. Server is available <br>2. Player is logged in <br>3. Player is in the game lobby
|Postconditions| 1. Game difficulty is selected
|Input| Researcher selects difficulty
|Output| Difficulty of a game of Mahjong Solitaire is determined
|Normal Execution Path| 1. Researcher selects difficulty level <br>2. Difficulty level of the Mahjong game is changed
|Exception Path| 1. EP1
|Test Description| 1. Test that after selection, the difficulty of the Mahjong game is changed
|Test Source| 

## 5. Begin A Game of Mahjong Solitaire

|||
|---|---|
|Triggering Event| Player is ready to begin a game of Mahjong Solitaire
|Description| The player confirms they are ready to begin the game
|Participating Actors| Player
|Preconditions| 1. Server is available <br>2. The player is logged in <br>3. The player has indicated they are ready to begin the game
|Postconditions| 1. The game begins
|Input| The player indicates they are ready to begin the game
|Output| The game begins
|Normal Execution Path| 1. System redirects the player to the game
|Exception Path| 1. EP1
|Test Description| 1. Test that when the player indicates to begin the game, the game begins
|Test Source| 

## 6. Cancel A Game of Mahjong Solitaire

|||
|---|---|
|Triggering Event| Researcher chooses to cancel the Mahjong game
|Description| Voids the Mahjong game
|Participating Actors| Player, Researcher
|Preconditions| 1. Player is currently playing a Mahjong game
|Postconditions| 1. The game is voided and they are returned to the game lobby as if the game never occurred
|Input| Researcher chooses to cancel the Mahjong game
|Output| The session is rolled back to before the game began
|Normal Execution Path| 1. Researcher indicates they are cancelling the game <br>2. Researcher confirms selection
|Exception Path| 1. EP1
|Test Description| 1. Test that the timer is rolled back to before the game began <br>2. Test that the player is returned to the game lobby
|Test Source| 

## 7. Pause Timer

|||
|---|---|
|Triggering Event| A Mahjong game ends
|Description| At the end of a Mahjong game, pause a non-visible timer
|Participating Actors| Player
|Preconditions| 1. Server is available <br>2. Player is logged in <br>3. A Mahjong Solitaire game has ended <br>4. Player is at the end screen
|Postconditions| 1. A non-visible timer has paused in the background
|Input| Player has completed a Mahjong game
|Output| A non-visible timer has paused in the background
|Normal Execution Path| 1. A non-visible timer has been paused
|Exception Path| N/A
|Test Description| 1. Test if the timer has paused in the background <br>2. Test that the timer will conclude the session when it runs down
|Test Source| 

## 8. Resume Timer

|||
|---|---|
|Triggering Event| A Mahjong game begins
|Description| At the beginning of a Mahjong game, resume a non-visible timer
|Participating Actors| Player
|Preconditions| 1. Server is available <br>2. Player is logged in <br>3. A Mahjong Solitaire game has begun
|Postconditions| 1. A non-visible timer has resumed in the background
|Input| Player has started a Mahjong game
|Output| A non-visible timer has resumed in the background
|Normal Execution Path| 1. A non-visible timer has been resumed
|Exception Path| N/A
|Test Description| 1. Test if the timer has resumed in the background <br>2. Test that the timer will conclude the session when it runs down
|Test Source| 

## 9. Select Mahjong Tile

|||
|---|---|
|Triggering Event| Player selects an unselected Mahjong tile
|Description| The player selects a Mahjong tile
|Participating Actors| Player
|Preconditions| 1. Server is available<br>2. Player is logged in<br>3. Player is currently in a game
|Postconditions| 1. Player is notified that they have selected a tile
|Input| Player selects a tile
|Output| Feedback is given to indicate that a tile has been selected
|Normal Execution Path| 1. Player selects a tile<br>2. Tile is selected
|Exception Path| 1. Tile is not currently selectable by the player <br>&emsp;a. Tile is not selected <br>&emsp;b. Feedback is given to indicate the tile cannot be selected
|Test Description| 1. Test that the tile is selected after the player’s selection <br> 2. Test that the player is notified on the selection of the tile <br> 3. Test that the selection of an unselectable tile does not select it <br> 4. Test that the player is notified that they were unable to select an unselectable tile
|Test Source| 

## 10. De-select Mahjong Tile

|||
|---|---|
|Triggering Event| Player selects a selected Mahjong tile
|Description| The player de-selects a Mahjong tile
|Participating Actors| Player
|Preconditions| 1. Server is available<br>2. Player is logged in<br>3. Player is currently in a game<br>4. Player has submitted a tile
|Postconditions| 1. Player is notified that they have de-selected a tile
|Input| Player selects a tile
|Output| Feedback is given to indicate that a tile has been de-selected
|Normal Execution Path| 1. Player de-selects a tile<br>2. Tile is de-selected
|Exception Path| 1. Tile is not currently selected by the player <br>&emsp;a. Tile is selected
|Test Description| 1. Test that the tile is selected after the player’s selection <br> 2. Test that the player is notified on the de-selection of the tile
|Test Source| 

## 11. Correct Tile Match

|||
|---|---|
|Triggering Event| Player has selected two tiles
|Description| Player has selected two tiles
|Participating Actors| Player
|Preconditions| 1. Server is available<br>2. Player is logged in<br>3. Player is currently in a game<br>4. Player has selected two matching tiles
|Postconditions| 1. Player is notified of a correct match<br>2. Tiles are removed from the board
|Input| Player selects two matching tiles
|Output| Player is notified of a correct match<br>Tiles are removed from the gameboard
|Normal Execution Path| 1. Player selects a tile<br>2. Player selects a second matching tile<br>3. Player is notified of a correct match<br>4. Both tiles are removed from the gameboard
|Exception Path| 1. Player selects tiles that do not match<br>&emsp;a. Player is not notified of a correct match
|Test Description| 1. Test that the player is notified of a correct match<br>2. Test that the tiles are removed from the gameboard 
|Test Source| 

## 12. Incorrect Tile Match

|||
|---|---|
|Triggering Event| Player selects two non-matching tiles
|Description| Player selects two non-matching tiles and feedback is given that they are incorrect
|Participating Actors| Player
|Preconditions| 1. Server is available<br>2. Player is logged in<br>3. Player is currently in a game<br>4. Player has selected two non-matching tiles
|Postconditions| 1. Player is notified of an incorrect match<br>2. Tiles are de-selected
|Input| Players selects two non-matching tiles
|Output| Player is notified of an incorrect match<br>Tiles are de-selected
|Normal Execution Path| 1. Player selects a tile<br>2. Player selects a second non-matching tile<br>3. Player is notified of an incorrect match<br>4. Both tiles are de-selected
|Exception Path| 1. Player selects tiles that  match<br>&emsp;a. Player is notified of a correct match<br>&emsp;b. Tiles are removed
|Test Description| 1. Test that the player is notified of an incorrect match<br>2. Test that the tiles are de-selected 
|Test Source| 

## 13. Notify Available Hint

|||
|---|---|
|Triggering Event| The player has made three attempts without a match
|Description| The player is notified they have gained access to a hint 
|Participating Actors| Player
|Preconditions| 1. Server is available<br>2. Player is logged in<br>3. Player is currently in a game
|Postconditions| 1. Feedback regarding the available hint is given
|Input| Player makes a third consecutive incorrect match
|Output| The player is notified they have gained access to a hint
|Normal Execution Path| 1. Player makes three consecutive attempts without a match<br>2. Player is notified of an available hint
|Exception Path| 1. EP1<br>2. The player already has a hint available and cannot receive another
|Test Description| 1. Test if notification is displayed on third attempt after a non-match<br>2. Test that extra hints are not given if the player chooses not to use the hint 
|Test Source| 

## 14. Give Hint

|||
|---|---|
|Triggering Event| Player requests a hint
|Description| Player is shown a valid move
|Participating Actors| Player
|Preconditions| 1. Server is available<br>2. Player is logged in<br>3. Player is currently in a game
|Postconditions| 1. The player is shown a valid move
|Input| Player selects hint option
|Output| A matching set of selectable of tiles are indicated
|Normal Execution Path| 1. Player requests hint<br>2. Hint is displayed
|Exception Path| 1. EP2
|Test Description| 1. Test that a valid move is given when requested<br>2. Test that a hint is no longer available to the user immediately after giving one 
|Test Source| 

## 15. Display Score

|||
|---|---|
|Triggering Event| Player has finished a game and would like to know how they performed
|Description| Show the player their overall score of the game that just finished
|Participating Actors| Player
|Preconditions| 1. Server is available<br>2. Player is logged in<br>3. Player has completed a game
|Postconditions| 1. Score of the previously played game is displayed on the scree
|Input| A completed game of Mahjong
|Output| Score of the previously played game is displayed
|Normal Execution Path| 1. Player finishes game<br>2. Score is displayed on the screen
|Exception Path| 1. EP1 (Alternate path)<br>&emsp;a. Player finishes game<br>&emsp;b. Pushing of data is failed and reported on screen
|Test Description| 1. Test that when the game is completed, the correct score is displayed<br>2. Test when the timer runs out, the correct score is displayed, for the progress in the previous game
|Test Source| 

## 16. Researcher Login

|||
|---|---|
|Triggering Event| Researcher would like to log into their researcher account to view data
|Description| Logs a researcher into the system
|Participating Actors| Researcher
|Preconditions| 1. Server is available
|Postconditions| 1. Researcher is redirected to researcher view in the web application
|Input| Researcher will input their login information and submit it
|Output| Researcher is redirected to researcher view in the web application
|Normal Execution Path| 1. Researcher fills out login form <br>2. Researcher submits login form <br>3. Researcher is redirected to the researcher view of the game
|Exception Path| 1. Login incorrect <br>&emsp;a. Login information is incorrect <br>&emsp;b. Researcher is redirected to the login screen with an error indicating that there are no matching credentials <br>2. EP1
|Test Description| 1. Test that the researcher credentials are validated correctly <br>2. Test that the researcher is redirected to the researcher view 
|Test Source| 

## 17. View Statistics

|||
|---|---|
|Triggering Event| Researcher would like to view the statistics obtained from the game data and participants
|Description| Store how information about tile de-selections for researchers
|Participating Actors| Researcher
|Preconditions| 1. Server is available<br>2. Researcher is logged in
|Postconditions| 1. Researcher is able to view various play statistics<br>2. Statistics will most likely be in forms such as graphs, tables, plot charts etc.
|Input| Researcher logs into the system
|Output| Various play statistics are displayed
|Normal Execution Path| 1. Researcher logs in<br>2. Statistics are displayed on screen
|Exception Path| 1. EP1 (Data fetch error)<br>&emsp;a. Researcher logs in<br>&emsp;b. Data fetch error message is displayed
|Test Description| 1. Cross check between graphs and data inside the database<br>2. Have a data fetch error and make sure the data fetch error is right
|Test Source| 
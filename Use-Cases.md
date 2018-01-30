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

## Use Cases

|Use Case Number||
|---|---|
|Use Case Name|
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

|Use Case Number|1|
|---|---|
|Use Case Name| Select Mahjong Solitaire from UniCog Games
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

|Use Case Number|2|
|---|---|
|Use Case Name| Player Login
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

|Use Case Number|3|
|---|---|
|Use Case Name| Researcher Login
|Triggering Event| Researcher would like to log into their researcher account to view data
|Description| Logs a researcher into the system
|Participating Actors| Researcher
|Preconditions| 1. Server is available
|Postconditions| 1. Researcher is redirected to researcher view in the web application
|Input| Researcher will input their login information and submit it
|Output| Researcher is redirected to researcher view in the web application
|Normal Execution Path| 1. Researcher fills out login form <br>2. Researcher submits login form <br>3. Researcher is redirected to the researcher view of the game
|Exception Path| 1. Login incorrect <br>&emsp;a. Login information is incorrect <br>&emsp;b. Researcher is redirected to the login screen with an error indicating that there are no matching <br>&emsp;&emsp;credentials <br>2. EP1
|Test Description| 1. Test that the researcher credentials are validated correctly <br>2. Test that the researcher is redirected to the researcher view 
|Test Source|


|Use Case Number|6|
|---|---|
|Use Case Name| Begin A Game of Mahjong Solitaire
|Triggering Event| Player is ready to begin a game of Mahjong Solitaire
|Description| The player confirms they are ready to begin the game
|Participating Actors| Player
|Preconditions| 1. Server is available <br>2. The player is logged in <br>3. The player has indicated they are ready to begin the game
|Postconditions| The game begins
|Input| The player indicates they are ready to begin the game
|Output| The game begins
|Normal Execution Path| 1. System redirects the player to the game
|Exception Path| 1. EP1
|Test Description| 1. Test that when the player indicates to begin the game, the game begins
|Test Source|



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

|Use Case Number||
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

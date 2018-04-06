[Return to Test List](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Tests)

&nbsp;

**Covers:** [UC10](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Use-Cases/_edit#10-conclude-a-mahjong-session), [UC13](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Use-Cases/_edit#13-conclude-timer)

Start from the game lobby.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/Lobby.png)

Set the Session Time Limit to the lowest value possible, 1 minute and 0 seconds.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/SelectTimer.png)

Click the Start Game button to start a normal game, then wait or play around. Do anything but finish the game. After a minute spent in the unpaused state, the session should end and an overlay should instantly appear (overriding anything else).

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/GameSessionEnded.png)

Click Finish, and you should be redirected to the player login screen.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/PlayerLogin.png)

&nbsp;

[Return to Test List](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Tests)
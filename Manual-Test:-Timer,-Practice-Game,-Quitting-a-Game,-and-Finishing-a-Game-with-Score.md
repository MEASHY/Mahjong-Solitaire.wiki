[Return to Test List](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Tests)

&nbsp;

**Covers:** [UC5](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Use-Cases/_edit#5-set-timer-duration), [UC6](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Use-Cases/_edit#6-begin-timer), [UC8](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Use-Cases/_edit#8-cancel-a-game-of-mahjong-solitaire), [UC9](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Use-Cases/_edit#9-conclude-a-mahjong-game), [UC11](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Use-Cases/_edit#11-pause-timer), [UC12](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Use-Cases/_edit#12-resume-timer), [UC22](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Use-Cases/_edit#22-display-score), [UC36](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Use-Cases/_edit#36-begin-a-practice-game-of-mahjong-solitaire)

Start from the game lobby.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/Lobby.png)

Play around with the minute and second fields of the Session Time Limit. Minutes should be constrained to the range [1,59] while seconds should be constrained to the range [0,59]. It should be impossible to have anything else in either input field.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/SelectTimer.png)

Click the Practice Game button to start a practice game. A practice game does not use the timer and records no stats. Make some selections and matches, and check the console to ensure that it isn't recording that it's incrementing stats.

Click the pause icon in the top left corner of the screen. This should bring up an overlay.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/GameQuit.png)

Click Resume and ensure that the game resumes and still plays properly.

Click the pause icon again, and this time hit Quit. You should be taken back to the lobby, and the Session Time Limit field should still be editable.

Now hit Start Game to start a normal game with the timer and stats. Pause and quit the game to go back to the lobby. The Session Time Limit should now say Time Left in Session, the minute and second input fields should be greyed out, and they should display the time you set minus the time spent in the game (so probably only a couple seconds).

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/TimeLeftQuit.png)

Start another practice game, then quit it. As the timer has already been started by the normal game it should still say Time Left in Session, but the amount shouldn't have changed even one second.

Now, refresh the page and start a normal game. Play the game through to completion, getting an ending screen displaying the time it took you and the number of matches you made. If audio is unmuted the game completion sound should play.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/GameFinish.png)

Hit Continue to return to the lobby, and ensure that the time it took you to complete was properly subtract from the initial set time.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/TimeLeftFinish.png)

The timer is paused when the game is paused, so start another game. Spend a short but definite amount of time waiting on the game screen, then pause and immediately quit. Ensure the time left is equivalent to how long you waited.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/TimeLeftFinishQuit.png)

Start another game, this time pausing immediately. Spend a short but definite amount of time waiting on the pause screen, then quit. Ensure the time left barely went down, as only a moment was spent unpaused.

&nbsp;

[Return to Test List](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Tests)
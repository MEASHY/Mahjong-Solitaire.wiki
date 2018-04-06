[Return to Test List](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Tests)

&nbsp;

**Covers:** [UC20](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Use-Cases/_edit#20-notify-available-shuffle), [UC21](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Use-Cases/_edit#21-shuffle-game)

Start from the game lobby.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/Lobby.png)

To test the shuffle you will have to reach an unsolvable game state. Picking a difficult layout like Emperor in the Turtles package and enabling beginner mode will make doing so much easier.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/ShuffleLobbySetup.png)

With the suggested lobby options, after hitting Practice Game or Start game you should get something like this.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/ShuffleStart.png)

The easiest way to reach an unsolvable state is to match everything on the sides and to leave the top tiles alone unless there are no other matches to make. Eventually when you reach an unsolvable state, immediately after the last correct match an overlay should appear.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/ShuffleOverlay.png)

Click Shuffle. The layout should rearrange itself such that there is now at least one valid match. If audio is unmuted the shuffle sound should play.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/ShuffleAfter.png)

&nbsp;

[Return to Test List](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Tests)
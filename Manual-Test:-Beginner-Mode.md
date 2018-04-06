[Return to Test List](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Tests)

&nbsp;

**Covers:** [UC26](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Use-Cases/_edit#26-enable-beginner-mode)

Start from the game lobby.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/Lobby.png)

Check the Enable Beginner Mode checkbox. Also select a layout that has multiple layers, like Twin 1 in the Boxes package.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/SelectBeginnerMode.png)

Start the game by either hitting Practice Game or Start Game. Any selectable tiles should be the normal tint, while all non-selectable tiles should be dimmed.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/BeginnerStart.png)

Ensure that selection works as it should, and that clicking on the dimmed tiles does nothing.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/BeginnerSelection.png)

Now make a correct match of two tiles that both have neighbouring dimmed tiles and are on top of dimmed tiles.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/BeginnerMatchCorrect.png)

Once the correct match animation completes, the tiles that are now selectable because of the match should undim.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/BeginnerUndim.png)

&nbsp;

[Return to Test List](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Tests)
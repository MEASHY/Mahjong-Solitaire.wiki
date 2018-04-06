[Return to Test List](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Tests)

&nbsp;

**Covers:** [UC7](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Use-Cases/_edit#7-begin-a-game-of-mahjong-solitaire), [UC14](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Use-Cases/_edit#14-select-mahjong-tile), [UC15](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Use-Cases/_edit#15-de-select-mahjong-tile), [UC16](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Use-Cases/_edit#16-correct-tile-match), [UC17](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Use-Cases/_edit#17-incorrect-tile-match)

Start from the game lobby.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/Lobby.png)

Start the game by either hitting Practice Game or Start Game.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/GameStart.png)

Click on any outside tile to select it. If audio is unmuted the selection sound should play.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/Selection.png)

Click the same tile to test deselecting it. If audio is unmuted the selection sound should play.

Next select a tile again, then select a non-matching tile. At first the tiles will highlight to indicate an incorrect match while if the audio is unmuted the incorrect match sound should play.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/MatchIncorrect.png)

After a brief moment the highlight should disappear and the second tile you clicked should be left highlighted.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/SelectionAfterIncorrect.png)

Now select two tiles that are matching. The tiles will highlight to indicate a correct match while if the audio is unmuted the correct match sound should play. The tiles will animate and slide off the board, fading away in a brief moment.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/MatchCorrect.png)

Make some more incorrect and correct matches. Ensure that in both cases you cannot select another tile until the highlighting disappears and, in the case of a correct match, the tiles disappear.

Also ensure that only tiles that can be "slid all the way to the left or right without disturbing other tiles" can be selected, and that anything that can't can't be selected.

&nbsp;

[Return to Test List](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Tests)
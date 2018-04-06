[Return to Test List](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Tests)

&nbsp;

**Covers:** [UC18](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Use-Cases/#18-notify-available-hint), [UC19](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Use-Cases/#19-give-hint), [UC34](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Use-Cases/#34-enable-hints)

Start from the game lobby.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/Lobby.png)

Check the Enable Hints checkbox.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/SelectHints.png)

Start the game by either hitting Practice Game or Start Game. Make some incorrect tile matches. After three incorrect matches in a row (with no correct matches in-between), a Hint button should appear on the right of the screen. Whenever the Hint button appears, if audio is unmuted the hint sound should play.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/HintInitialButton.png)

Without clicking the Hint button, make a correct match. The button should disappear with the tiles.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/HintInitialMatch.png)

Now make three more incorrect matches and have the Hint button appear again.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/Hint.png)

Click the Hint button. The button should disappear and two matching tiles should be highlighted. At first they will pulse, then after a brief moment they will stop pulsing and remain highlighted. Ensure that it deselected the tile you had selected.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/HintHighlight.png)

Ensure that selecting and deselecting either hinted tile does not remove the hint highlighting when the tiles are deselected.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/HintSelection.png)

Ensure that making an incorrect match involving either hinted tile does not remove the hint highlighting when the tiles are deselected. Also make three more consecutive incorrect matches to ensure that the Hint button does not appear again (as a hint is already in play).

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/HintMatchIncorrect.png)

Now make a correct match. Regardless of whether the correct match includes both, one, or neither of the hint tiles, the hint highlighting should go away.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/HintMatchCorrect.png)

Make three more consecutive incorrect matches to get the Hint button to appear again. Now, quickly, make an incorrect tile match, and while the tiles are still highlighted click the Hint button. Clicking the hint button should "override" the incorrect match, immediately removing its highlighting. The hint deselecting the current selection should also override the newly selected tile in the incorrect match.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/HintIncorrectBeforeButton.png)

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/HintIncorrectAfterButton.png)

&nbsp;

[Return to Test List](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Tests)
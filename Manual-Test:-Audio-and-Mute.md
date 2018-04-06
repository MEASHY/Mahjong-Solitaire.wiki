[Return to Test List](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Tests)

&nbsp;

**Covers:** [UC27](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Use-Cases/_edit#27-mute-audio), [UC28](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Use-Cases/_edit#28-unmute-audio), [UC29](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Use-Cases/_edit#29-play-game-audio)

Start from the game lobby.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/Lobby.png)

There are 6 total sounds in the game.

Start the game by either hitting Practice Game or Start Game. Make some selections and deselections to test the selection sound.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/AudioSelection.png)

Make an incorrect match to test its sound.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/AudioMatchIncorrect.png)

Make a correct match to test its sound.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/AudioMatchCorrect.png)

Now hit the volume icon in the top right corner. It should swap to a mute icon.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/AudioMute.png)

All sounds should now be disabled. Selection and deselection:

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/AudioMuteSelection.png)

Incorrect matches:

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/AudioMuteMatchIncorrect.png)

Correct matches:

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/master/Documentation/Manual%20Tests/AudioMuteMatchCorrect.png)

After testing for no sounds while muted, click the icon again to unmute and test that sound plays again.

For the other 3 sounds see their respective feature tests for how to accomplish them:
- [Hint](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Hints)
- [Shuffle](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Shuffle)
- [Game Complete](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Test:-Timer,-Practice-Game,-Quitting-a-Game,-and-Finishing-a-Game-with-Score)

&nbsp;

[Return to Test List](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Manual-Tests)
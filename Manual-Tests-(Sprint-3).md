## Tile Selection

In order to manually test tile selection, a Mahjong game must be started.
A single layer layout is recommended for testing.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/62ffe2019e2ab8f784322e807a053bcd1a95927f/Documentation/Manual%20Tests/Tile%20De-Selection.png)

Next, click the top left tile. The tile should highlight itself yellow to indicate selection.
If the tile has not been highlighted yellow, the test has been failed.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/62ffe2019e2ab8f784322e807a053bcd1a95927f/Documentation/Manual%20Tests/Tile%20Selection.png)

## Tile De-selection

In order to manually test tile de-selection, a Mahjong game must be started and a tile must already be selected.
A single layer layout is recommended for testing.
For consistency, the top left tile should be the tile that has already been selected.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/62ffe2019e2ab8f784322e807a053bcd1a95927f/Documentation/Manual%20Tests/Tile%20Selection.png)

Click the top left tile, highlighted yellow above. The tile should unhighlight itself and become white, indicated de-selection. 
If this behaviour does not occur, the test has been failed.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/62ffe2019e2ab8f784322e807a053bcd1a95927f/Documentation/Manual%20Tests/Tile%20De-Selection.png)

## Correct Match

In order to manually test correct matching, a Mahjong game must be started.
A single layer layout is recommended for testing.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/62ffe2019e2ab8f784322e807a053bcd1a95927f/Documentation/Manual%20Tests/Tile%20De-Selection.png)

Next, select two tiles that are matching. 
When the second tile has been selected, both tiles should disappear and the tiles next to them should become selectable.
If either of these conditions are not met, the test has failed.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/62ffe2019e2ab8f784322e807a053bcd1a95927f/Documentation/Manual%20Tests/Correct%20Match.png)

## Incorrect Match

In order to manually test correct matching, a Mahjong game must be started.
A single layer layout is recommended for testing.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/62ffe2019e2ab8f784322e807a053bcd1a95927f/Documentation/Manual%20Tests/Incorrect%20Match%20Start.png)

Next, select two tiles that do not match.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/62ffe2019e2ab8f784322e807a053bcd1a95927f/Documentation/Manual%20Tests/Incorrect%20Match%20Selection.png)

When the second tile has been selected, only the second tile should be highlighted.

![](https://github.com/MEASHY/Mahjong-Solitaire/blob/62ffe2019e2ab8f784322e807a053bcd1a95927f/Documentation/Manual%20Tests/Incorrect%20Match%20Made.png)

If either of these conditions are not met, the test has failed.
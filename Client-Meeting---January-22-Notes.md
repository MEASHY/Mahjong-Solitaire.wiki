## Table Of Contents
|Topics|
|------|
[Attendance](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Client-Meeting---January-22-Notes#attendance)|
[Questions and Discussions before Main Questions](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Client-Meeting---January-22-Notes#opening-questions-and-discussions)|
[Purpose of Mahjong Solitaire](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Client-Meeting---January-22-Notes#purpose-of-mahjong-solitaire)|
[The Product Desired - Solitary Mahjong Game](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Client-Meeting---January-22-Notes#the-product-desired---solitary-mahjong-game)|
[To-Do](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Client-Meeting---January-22-Notes#to-do)|

## Attendance
* Members In Attendance: Adam, Eddy, Hayden, Stuart, YiJi

## Meeting Notes
### Opening Questions and Discussions
* Ken wanted this game and they discussed ways they could implement this before
    * Past ideas include modifying an existing word search game but replacing it with chinese characters and producing idioms
    * Creating a Mahjong game from scratch (which is now our project)
* Discussed at a high level what the game was again. Filling Ken in with what has been pitched to us to make sure everyone was on the same page.

### Purpose of Mahjong Solitaire
* Our target audience is mainly seniors, and this game is meant to help with memory and retention
    * We want something simple so there is less of a learning curve and they can just play 
    * Some seniors may have dementia or Alzheimer's, so we’re trying to tap into the old memories of users who have played Mahjong before
    * Our UI will need to be intuitive and large so it doesn’t strain their eyes
        * We’ll also need to account for colourblindness (red-green being the most common kind)
    * It also means they will get tired after playing each game, so we should give them time to rest

### The Product Desired - Solitary Mahjong Game
* There are piles of Mahjong tiles, but we are doing tile matching (not actual Mahjong)
    * Possibility to retain Mahjong concepts such as triplets, quadruplets, and runs, but for now we will aim for pairs
    * Flowers, Winds, Honours, and other special tiles can be ignored or used to gain extra points
* The game ends when every tile has been matched up
* A smaller grid is desirable, likely 8x8 or something smaller
* Think of the game as a Mahjong-Rummy combination
* A Bejeweled style implementation was suggested as an alternative to pointing and clicking
    * We eventually settled on working on point and click for matching, but this is an implementation we can fall back on in case that doesn’t work the way we want it to
* Rule base is not solid and will have to be created by the team and consulted with the client
* We will begin development of the game in a unidimensional layer, multiple layers will be discussed later on.
* Pieces will be selected by tapping on them
* Time limited to 15 minutes






## To-Do



## Table Of Contents
|Topics|
|------|
[Attendance](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Client-Meeting---January-22-Notes#attendance)|
[Questions and Discussions before Main Questions](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Client-Meeting---January-22-Notes#opening-questions-and-discussions)|
[Purpose of Mahjong Solitaire](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Client-Meeting---January-22-Notes#purpose-of-mahjong-solitaire)|
[The Product Desired - Solitary Mahjong Game](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Client-Meeting---January-22-Notes#the-product-desired---solitary-mahjong-game)|
[General Questions About The Game](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Client-Meeting---January-22-Notes#general-questions-about-the-game)|
[To-Do](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Client-Meeting---January-22-Notes#to-do)|

## Attendance
* Members In Attendance: Adam, Eddy, Hayden, Stuart, YiJi

## Meeting Notes
### Opening Questions and Discussions
* Ken wanted this game and they discussed ways they could implement this before
    * Past ideas include modifying an existing word search game but replacing it with chinese characters and producing idioms
    * Creating a Mahjong game from scratch (which is now our project)
* Discussed at a high level what the game was again. Filling Ken in with what has been pitched to us to make sure everyone was on the same page.

[Return to Top](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Client-Meeting---January-22-Notes)

### Purpose of Mahjong Solitaire
* Our target audience is mainly seniors, and this game is meant to help with memory and retention
    * We want something simple so there is less of a learning curve and they can just play 
    * Some seniors may have dementia or Alzheimer's, so we’re trying to tap into the old memories of users who have played Mahjong before
    * Our UI will need to be intuitive and large so it doesn’t strain their eyes
        * We’ll also need to account for colourblindness (red-green being the most common kind)
    * It also means they will get tired after playing each game, so we should give them time to rest

[Return to Top](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Client-Meeting---January-22-Notes)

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

[Return to Top](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Client-Meeting---January-22-Notes)

### General Questions About The Game

**1. Can you provide a full list of all the play information you’re looking for? What about things like incorrect matches?**
   
   _User_
   * _They need to know when they make a mistake._
   * _They should know that they made a correct move._
   * _Score can be displayed at the very end of the game (having the score displayed on the screen can get distracting)_

   _Researcher_
   * _Number of attempts_
   * _Number of successes_
   * _Number of Failures_
   * _How much they select and deselect it_
   * _Number of hints_
   * _Games, dates, layouts_
   * _Export data to Excel sheet_

   _These will be needed for each participant and each time they’ve played_

**2. How should puzzles be generated? (premade puzzles, randomly placed tiles, randomly placed tiles in a specific shape, etc.)**
   * _Start off with premade puzzles, then we can do random generation later on._
   * _Best to start off with premade puzzles so that we can standardize evaluations_
   * _Talk with Victor to ask about how he implemented Bejeweled_





## To-Do



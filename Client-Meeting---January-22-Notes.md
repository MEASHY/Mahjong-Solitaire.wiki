## Table Of Contents
|Topics|
|------|
[Attendance](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Client-Meeting---January-22-Notes#attendance)|
[Questions and Discussions before Main Questions](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Client-Meeting---January-22-Notes#opening-questions-and-discussions)|
[Purpose of Mahjong Solitaire](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Client-Meeting---January-22-Notes#purpose-of-mahjong-solitaire)|
[The Product Desired - Solitary Mahjong Game](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Client-Meeting---January-22-Notes#the-product-desired---solitary-mahjong-game)|
[General Questions About The Game](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Client-Meeting---January-22-Notes#general-questions-about-the-game)|
[Game Features and Design](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Client-Meeting---January-22-Notes#game-features-and-design)|
[Researcher and Player Interface](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Client-Meeting---January-22-Notes#researcher-and-player-interface)|
[Summary](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Client-Meeting---January-22-Notes#summary)|
[To-Dos](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Client-Meeting---January-22-Notes#to-dos)|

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
   * _User_
       * _They need to know when they make a mistake_
       * _They should know that they made a correct move_
       * _Score can be displayed at the very end of the game (having the score displayed on the screen can get distracting)_

   * _Researcher_
       * _Number of attempts_
       * _Number of successes_
       * _Number of Failures_
       * _How much they select and deselect it_
       * _Number of hints_
       * _Games, dates, layouts_
       * _Export data to Excel sheet_
       * _These will be needed for each participant and each time they’ve played_
  
**2. How should puzzles be generated? (premade puzzles, randomly placed tiles, randomly placed tiles in a specific shape, etc.)**
   * _Start off with premade puzzles, then we can do random generation later on_
   * _Best to start off with premade puzzles so that we can standardize evaluations_
   * _Talk with Victor Guana to ask about how he implemented Bejeweled_

**3. Is this game purely for research purposes? Would you allow the users to play out of their examination time frame? If so, how should this be addressed?**
   * _Gameplay, about 15-20 minutes to get a good sense of the game_
   * _Evaluation of effectiveness - literature suggest that the game needs to be played at least twice a week and 15 minutes each time to be effective_
   * _Looking at engagement data_
   * _Game will require a login, so we will probably not allow users to use this game outside of testing periods for the time being_

**4. In the specifications, you mention that this will be a tablet based game. Is this the only way of interaction the users will have with the game? What kind of tablet are you thinking of using?**
   * _The client will be using an ASUS Zenpad10, specifically the P00C(Z300M)_
   * _They have some references that say that this tablet is one of the better ones to use for studies, since there may not be as many faults for the operation of the tablet button wise_

[Return to Top](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Client-Meeting---January-22-Notes)

### Game Features and Design

**1. Can a puzzle become unsolvable or should the puzzle be solvable at every move?**
   * _The game should always be solvable_
   * _We want to be tracking the cognitive ability of users and this is done with measuring based on time_
   * _Therefore all puzzles must be solvable at every move_

**2. Can we have access/screenshots/video of the other games already produced for reference regarding style?**
   * _We were directed to Mahjong.com to get an idea of the game we are developing._
   * _We want to make sure that the game is **realistic** and **recognizable** since we want to tap into the memories of the potential users._
   * _Make use of contrast for color blind users. Help them distinguish between the foreground and background_

**3. How did you want the player to progress through “different levels of difficulty”?**
   * _We discussed how we would want a warm up period for games. This would get users minds running to start their cognitive tasks_
   * _Level selection_
       * _Game auto detects if the player can move onto the next level (not needed for earlier implementations of the game)_
   * _Difficulty selection that would require the researcher to select the level manually._

**4. Are there existing assets that we could use, or should we create them?**
   * _We do not have any assets, and therefore would have to create them ourselves._

[Return to Top](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Client-Meeting---January-22-Notes)

### Researcher and Player Interface

**1. What kind of things are we looking for in the researcher end of the application? (Graphical displays, statistics etc. or are we just looking to store the data using the API provided to us?)**
   * _There is currently no researcher interface. To obtain data, researchers currently have to receive dumps or exports of the data inside the system, which would then have to be processed in other formats before they actually use it. To ease this we could, but are not required to:_
       * _Implement a interface for the researcher to view statistics without having to export the data._
       * _Allow for export of the data into a spreadsheet so they can use it in their other systems._

**2. What data should we display for the user? (number of hints, time elapsed, moves made, # of moves available, etc)**
   * _Hints - after about 3 failed attempts, we can highlight a possible solution. This was left fairly open, and can be discussed further later on in development as well._

**3. Where do we move the user to after completing the puzzle? (move back to difficulty choice, show stats of the game, repeat the game)**
   * _The game should run for 15 minutes (with some included break time in between) and cut the user off at 15 minutes to allow for consistent datasets._
   * _Ideally we would want the game to progress itself, but we could allow some interaction of the researcher for now. _
   * _We can test this internally to see how the progression goes. We can also get the client(s) to test this to see how they feel about the flow of the implementations._

**4. Is there a list of everything you want to display to the user, or do some things not matter whether they’re included or not? (Display number of free tiles remaining? Display number of matches possible? Etc.)**
   * _As discussed earlier, we do not want to fill the display with much other than the game. This is because some users may find that the scores and extra material displayed distracting._

[Return to Top](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Client-Meeting---January-22-Notes)

### Summary
* Games concept was discussed with the client.
    * Narrowed the requirements of what we are creating
    * Bring everyone onto the same page. Making sure that our client’s idea and our developers understanding of what we are creating matches.
* Discussed details of the user side of the application and what is expected.
* Discussed the researcher side of the application and what is expected and desired if possible. 
* Gained significant amount of information we can use to start developing our documentation from.

[Return to Top](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Client-Meeting---January-22-Notes)

## To-Dos
* Create clear use cases that correspond to user stories
* Define a glossary of terms
* Design a navigation diagram with clear flow of use cases
* Design a mock UI
* Create UML class diagrams
* Write a project description
* Decide on a viable release plan

[Return to Top](https://github.com/MEASHY/Mahjong-Solitaire/wiki/Client-Meeting---January-22-Notes)

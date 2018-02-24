## Table Of Contents

|Topics|
|------|
[Attendance](#attendance)
[Meeting with 402 Consultant](#meeting-notes---402-consultant-ta-not-present)
[Team Meeting](#meeting-notes---team-meeting-only-team-members-present)
[TA Feedback on GitHub Wiki](#meeting-notes---ta-feedback-on-github-wiki)
[To-Dos](#to-dos)

## Attendance

* Team Members In Attendance: Adam, Eddy, Hayden, Malcolm, Stuart, YiJi
* Other Attendees: Alex (402 Consultant), Mashrura (TA Consultant)

## Meeting Notes - 402 Consultant (TA not present)

* GANTT chart is a good idea to have
    * Try to plan for extra time. Do not plan it so that everyone is on a tight schedule. This will lead to many problems when any one person falls behind, or can not finish any part in time.
    * Focus on backend functionality first, then take a look at the front end and making things nice.
* Have meaningful commits, commit often, and comment on each others commits. Interact with each other on github.
* Use of the issue tracker is important, it shows our progress, and that we are doing things. It is a place where our work is logged.
* Put everything on GitHub. This will make things easier for people to find and access.
* Managing branches
    * We may want to use a Master and Develop branch, and have everyone else branch from the develop branch.
* Make sure that everyone's machine is configured properly, and runs without problems.
    * **Do not create workarounds because this will cause problems later on in development.**
* Getting direct feedback from our client will be best if possible. Have them use the application and see how they react.
* Try to keep the amount of detail in the Wiki of our application just right. We should try to hit a sweet spot that we do not really know about.
* Level of detail for the UI
    * Screen shots
    * Link use cases to specific screen shots and transitions
    * Organize the storyboard
    * If the client has any pictures, we can use those too
    * We have https://github.com/CMPUT301F14T03/lotsofcodingkitty that was provided to us from the course as a good reference. The only complaint that they had before was that the storyboard was a bit hard to follow, but besides that it was good.
* **Try to interconnect the use cases, uml, and entire document.**
* Show that we understand what parts are talking to each other (UML)
    * We do not need to show really low level design, this is only supposed to portray the high level design.
    * Class names, and maybe some major functions can be included.
    * Does not have to be all correct at the first stage. The application will grow, and we will have to make changes later on.
* Create issues with use cases
    * Make our Cybera problem with Floating IP an issue. This shows our progress, and that we are doing things.
    * Anything outside of coding that pertains to our development can also be logged as an issue.
* Talking to other groups in the class may help us with insights to libraries we may not have found if we are working on similar frameworks.

[Return to Top](#table-of-contents)

## Meeting Notes - Team Meeting (only team members present)

* Showed the current state of the UI storyboard
    * Added people to view and comment later
* Meeting notes from last week and this meeting need to be put up after some editing
    * Stuart will be putting them on the GitHub wiki after YiJi and Eddy have edited them
* Agreed to putting things on the issue tracker
    * Mainly things like changing the UML to fit Alex’s suggestions and updating the wiki
* Travis CI - can investigate and see if we can use this on Cybera
* Meeting with Victor tomorrow
    * Make questions for what we want to ask about UniCog
    * Ask how we should be dealing with data
* Release planning will be finished tonight by Eddy and YiJi and shared with everyone for feedback

[Return to Top](#table-of-contents)

## Meeting Notes - TA Feedback on GitHub Wiki

* Glossary
    * We should have a list of words
    * Making the glossary look like an index of a book would be a good idea. Eg. words that start with “A” are under a header A
* Navigation Panel in the wiki page
    * Currently, there is no logical order in this and something should be done.
    * This should represent something similar to a table of contents. Eg:
        * Home, README
        * User story or use cases
        * Story board
            * Mock up
        * High level design (UML)
        * Release Plan, GANTT chart
        * Glossary
        * References
        * Meetings
            * 29 jan
            * 31 jan
* GANTT chart is suggest for release planning
* Use Cases
    * **For all use cases, get rid of Input and Output rows since they are repetitive**
    * Use Case 1 - Determined that web browser will handle navigation, so it was fine
    * Use Case 2 - After explaining player login, it was okay
    * Use Case 11
        * Non-matching tile selection is a normal execution path so it isn’t an exception
        * Get rid of it - replace with N/A
    * Use Case 12
        * Same as 11 - Get rid of the exception - replace with N/A
* UML
    * The diagram is okay, but we should add a legend
        * Description of each shape
        * Differences between arrows
        * Colours
* Release Plan
    * Gantt chart and issue tracker need to be completed
    * Each use case should have an issue
        * Assign all issues to people - these can be changed later but for now the issues assigned should match what is listed in the Gantt chart

[Return to Top](#table-of-contents)

## To-Dos

* Everyone
    * Come up with questions for our UniCog meeting with Victor
    * Review the GANTT chart when it’s complete
* Stuart
    * Update the UML with Alex’s and the TA’s suggestions
    * Put edited meeting minutes from last week and this meeting on the wiki
    * Add alphabetic headings on the Glossary
    * Add a custom sidebar and organize it in the manner the TA described
* Eddy
    * Complete UI with use case flow and get feedback from team
    * Finish revising meeting minutes
* YiJi
    * Finish revising meeting minutes
    * Complete UI with use case flow and get feedback from team
    * Complete GANTT chart and share it with everyone for feedback

[Return to Top](#table-of-contents)
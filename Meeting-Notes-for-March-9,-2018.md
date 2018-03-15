## Table Of Contents

|Topics|
|------|
[Attendance](#attendance)
[What's Been Done](#whats-been-done)
[Last Minute Feedback](#last-minute-feedback)

## Attendance

* Team Members In Attendance: Eddy, Hayden, Malcolm, Stuart, YiJi
* Other Attendees: Mashrura (TA Consultant)

## Meeting Notes - Feedback from Mashrura

### What's Been Done

* Testing
    * We can not test automatically in phaser
    * In phaser, there are three phases, preload, create, and update
    * We can test in the preload phase
    * The other two phases change the scope of our other JS file
        * Any testing that are done in these two phases. Phaser changes the scope to itself, so the tests can not get out after going in.
    * Mashrura: For sprint 3, if we can not do automatic testing, we can just have the demos and then add screenshots that we have shown that the testing has been done
        * Cases that we are testing, and the description of the test that is being done
* Feedback for the Navigation diagram
    * Mockups are different from the storyboard
        * We should be showing individual screens and describing them
        * These can be shown on separate pages if we desire
* Traceability Matrix
    * Mashrura will have to get back to us on this one later
* Addressing our feedback from our 402 consultant
    * They said that our layout and tilenode class should not be grouped together in the same file
        * Mashrura: if it works better for us and does not conflict with the coding standards that we have set out, then it should be fine
* Wiki
    * Difficulty selection has been updated to package selection with the new requirements from the client
* What we have done/will do
    * Stuart
        * The game was mostly hard coded, so the things are now going to be read dynamically in the json files
        * We can now select the packages now instead of difficulties
        * The fields can now be configured in the lobby and will be reflected in the rendered game
        * The games that load are no longer hard coded. We can select the games and tilesets that are used depending on what is selected on the configuration screen
        * Timer is now added
        * Configuration of the timer will be implemented later on, but during sprint 3
        * Will try to demonstrate the tests later on
    * For testing, we might be able to do some automatic testing for the lobby and logins
    * We can do testing on the game session stuff in our javascript files

[Return to Top](#table-of-contents)

### Last Minute Feedback

* We will be seeing her again on Wednesday. This day she wants to see what we will be submitting, and answering any other questions we may have before the end of the sprint.
* Partial implementation of a use case does not count
    * Small use cases that are done do count though
* Add sprint 1 issues to sprint 1
    * Then finish sprint 1
* Do not close our sprints for viewing purposes

[Return to Top](#table-of-contents)
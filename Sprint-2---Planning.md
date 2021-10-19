**Meeting #:** 3 <br/>
**Date:** October 18th, 2021. 6 PM <br/>
**Scrum Master:** Julian <br/>
**Meeting Duration:** 39 mins

***

### Notes
* Selecting what user story's we will do for sprint 2. Some of these are optional, though we will put them as in progress for now. (may decide to not do them later).
  * Quick link to stories: https://docs.google.com/spreadsheets/d/1gGWP4yACM6liDRyicvZetJgKbyVpMM0OoZKmrnJqDbM/edit#gid=0
  * A lot of work does depend on being able to move pieces and the algorithm behind it so we will work on it first and decide how to balance stories out.
* Since a lot of the foundational work is done, the group members who did less programming will transition to working on the game itself. Developers will just keep doing what they have been doing.
* We want the game to be in a mostly playable state by the end of sprint 2. Then the game + multiplayer + polish should be done by sprint 3.
* Discussing the algorithm of moving pieces / tracking the location of the piece relative to the board.
  * Currently we use a 2D array to instantiate pieces. Using this, we can track the position of a piece using a certain tag. The tag would contain its board location (eg. A1, C3) which would be used to indicate what piece could go where.
    * Eg. A red piece at A1 could only go to B2 as going left is off the board.

### Action Items
More details in the product backlog/Github issues tab.

* **Andrew:** Menu user story
* **David:** Restart game user story
* **Julian:** Co-devloping piece movement + tile recognition
* **Phill:** Co-devloping piece movement + tile recognition

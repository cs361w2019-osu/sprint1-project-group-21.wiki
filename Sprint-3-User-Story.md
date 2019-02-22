
    Card: (“As a [user], I want [function], so that [value]”)
    Conversation: (Details that clarify the user story)
    Confirmation: (Tests to show when the User Story is completed)

Card: "As a user, I want to have battleship captain's quarters, so that the game is more challenging"

Conversation: The captain's quarters act as a normal part of a ship that takes two hits to sink. The first hit is reported as a miss.

Confirmation:
- Captain's quarters can only be selected for ships of size 3 or more
- Captain's quarters can only be present on a single square for each of these ships
- Captain's quarters always reports a miss upon first "hit" received
- Captain's quarters reports its ship as sunk upon being hit twice
- The remainder of the ship is reported as sunk and represented on the user interface

***

Card: "As a user, I want to be able to use a 'sonar pulse' weapon that allows me to see enemy ships within a radius, so that the game is more complex"

Conversation: The sonar pulse weapon reveals enemy ship positions within ~3 blocks of the origin point. It can only be used twice per game and only after the first enemy ship has been sunk.

Confirmation:
- Sonar pulse is only available after at least one enemy ship is sunk
- Sonar pulse reveals enemy ships within its range that are not yet hit or sunk
- Sonar pulse does not reveal captain's quarters of any ship
- Sonar pulse can only be used twice
- Sonar pulse consumes the user's turn

***

Card: "As a user, I want to be able to use many different types of ships, so that the game is more interesting"

Conversation: Users should be able to choose from more than three types of ships.

Confirmation: 
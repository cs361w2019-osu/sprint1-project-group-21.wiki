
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
- Independent: Captain's quarters can be implemented without current features
- Negotiable: Captain's quarters can vary in application; i.e. greater health, restricted ships, etc.
- Valuable: Captain's quarters adds value to user in the form of gameplay with greater complexity
- Estimable: The implementation can be estimated to be complete and impact other functions minimally
- Small: Captain's quarters can be implemented with current features and requires a small addition
- Testable: Captain's quarters can use current testing to confirm its functionality

***

Card: "As a user, I want to be able to use a 'sonar pulse' weapon that allows me to see enemy ships within a radius, so that the game is more complex"

Conversation: The sonar pulse weapon reveals enemy ship positions within ~3 blocks of the origin point. It can only be used twice per game and only after the first enemy ship has been sunk.

Confirmation:
- Sonar pulse is only available after at least one enemy ship is sunk
- Sonar pulse reveals enemy ships within its range that are not yet hit or sunk
- Sonar pulse does not reveal captain's quarters of any ship
- Sonar pulse can only be used twice
- Sonar pulse consumes the user's turn
- Independent: Sonar pulse requires minimal external implementation (first-ship-down, triggering turn-end)
- Negotiable: Sonar pulse can vary in size, quantity, shape, and detection
- Valuable: Sonar pulse increases value to the user who can perform a unique action from traditional shots
- Estimable: Sonar pulse has slightly greater impact to functionality but can still be implemented
- Small: Sonar pulse is a mostly-independent feature that does not over-extend into additional actions
- Testable: Sonar pulse has restrictions that simplify its confirmed functionality

***

Card: "As a user, I want to be able to use many different types of ships, so that the game is more interesting"

Conversation: Users should be able to choose from more than three types of ships.

Confirmation:
- User can place an additional form of ship
- Ship can include a square of captain's quarters (once implemented)
- A maximum number of ships can be placed (further cannot be, OR all can be)
- Independent: Additional ships extends on current function definitions
- Negotiable: Amount of ships, shape, size, and other features can vary depending on user story
- Valuable: Additional ships adds complexity while still being a small feature
- Estimable: Feature is extremely reasonable and can be implemented without intersecting other functions
- Small: Feature is similar to existing code that can be appended
- Testable: Current testing can confirm the functionality of placing ships to a set number
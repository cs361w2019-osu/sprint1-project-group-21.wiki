### Captain's Quarters

As a user, I would like the feature of an area of the ship that has more durability than the rest of the ship while risking a sunk ship if it should be destroyed. The captain's quarters should not report to my opponent that it has been hit upon receiving its first hit.

- Captain's quarters can only be selected for ships of size 3 or more
- Captain's quarters can only be present on a single square for each of these ships
- Captain's quarters always reports a miss upon first "hit" received
- Captain's quarters reports its ship as sunk upon being hit twice
- The remainder of the ship is reported as sunk and represented on the user interface

Independent: Captain's quarters can be implemented without current features
Negotiable: Captain's quarters can vary in application; i.e. greater health, restricted ships, etc.
Valuable: Captain's quarters adds value to user in the form of gameplay with greater complexity
Estimable: The implementation can be estimated to be complete and impact other functions minimally
Small: Captain's quarters can be implemented with current features and requires a small addition
Testable: Captain's quarters can use current testing to confirm its functionality

***

### Sonar Pulse

As a user, I want a sonar pulse feature that allows me to scope out the ship placement of my opponent. I should be able to use it once I've sunk at least one of their ships, and up to a maximum of twice per game. It should reveal all squares of enemy ships except for those which are captain's quarters. The sonar pulse should be tested with a radius of 3 squares (including the center square).

Confirmation:
- Sonar pulse is only available after at least one enemy ship is sunk
- Sonar pulse reveals enemy ships within its range that are not yet hit or sunk
- Sonar pulse does not reveal captain's quarters of any ship
- Sonar pulse can only be used twice
- Sonar pulse consumes the user's turn

Independent: Sonar pulse requires minimal external implementation (first-ship-down, triggering turn-end)
Negotiable: Sonar pulse can vary in size, quantity, shape, and detection
Valuable: Sonar pulse increases value to the user who can perform a unique action from traditional shots
Estimable: Sonar pulse has slightly greater impact to functionality but can still be implemented
Small: Sonar pulse is a mostly-independent feature that does not over-extend into additional actions
Testable: Sonar pulse has restrictions that simplify its confirmed functionality

***

### Additional Ships

As a user, I want to be able to use additional types of ships. They may be at the developer's discretion, but at minimum a ship of length 5 should be added to the game. Perhaps I can still only place 3 ships, but I can choose which ones I'd like on my board.

Confirmation:
- User can place an additional form of ship
- Ship can include a square of captain's quarters (once implemented)
- A maximum number of ships can be placed (further cannot be, OR all can be)

Independent: Additional ships extends on current function definitions
Negotiable: Amount of ships, shape, size, and other features can vary depending on user story
Valuable: Additional ships adds complexity while still being a small feature
Estimable: Feature is extremely reasonable and can be implemented without intersecting other functions
Small: Feature is similar to existing code that can be appended
Testable: Current testing can confirm the functionality of placing ships to a set number
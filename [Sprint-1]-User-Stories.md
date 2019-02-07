1) As a player, I want to be able to place all three of my ships in any valid location and orientation, so that I can always create a unique round of gameplay. I want the game to correct and re-prompt me to place my ships in valid locations so that gameplay can continue immediately and smoothly, and I want the CPU to operate within the same limitations for fun and fairness.
- Optional: I want to be able to place the ships in any order I choose.
Acceptance test: 
* Ships cannot be placed outside of the board
* Ships cannot be placed over existing ships
* re-prompt upon attempt to overwrite existing ships

2) As a player, I want to be able to select exactly where I would like to "shoot", so that I can play the game as it was intended. I want the game to correct and re-prompt me to select a valid location (on-board, not previously shot-at) so that gameplay can continue immediately and smoothly.
Acceptance test:
* 'Shots' cannot be placed outside of the board
* 'Shots' cannot be placed over existing shots
* Re-prompt upon attempt to 'shoot' on existing 'shot'

3) As a player, I want to receive proper feedback upon a successful shot, so that I may determine my future actions into my own style of gameplay. I want to know when I've missed the enemy or hit the enemy (and if so, whether a ship has been sunk). If a ship is sunk, I want to be informed or be able to determine which ship has been sunk.
- Acceptance test: user is informed of every hit and miss each turn
- Acceptance test: user is informed of CPU's ship being sunk
- Acceptance test: user can determine if any of their ships are sunk

4) As a player, I want to see the actions of myself and the CPU, so that I can determine what has been done and what I can do each round.

- Acceptance test: user can see previous actions as determined by hits and misses on opponent's board.
- Acceptance test: user can see previous actions of CPU as determined by hits and misses on user's board.
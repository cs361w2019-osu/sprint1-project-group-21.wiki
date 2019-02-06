## Tyson - Error State
* https://github.com/cs361w2019-osu/sprint1-project-group-21/blob/master/images/error_state.JPG

## Rami - Regular State
* https://raw.githubusercontent.com/cs361w2019-osu/sprint1-project-group-21/master/images/final%20regular%20state.jpg

wants:
* introductory/splash screen (play, difficulty select)
- difficulty affects CPU ship placement and higher-level shooting decisions, difficulty affecting visibility, ship outline when sunk)
* move history always-visible
- mouseover show snapshot of game at that moment in game (grayscale)
* win/lose outro console with option to play again
- include stats or stat table (accuracy, # hits/misses, boats remaining)
* settings/reset button to restart (toggle move history, ship health/stats, vertical/horizontal layout, etc.)
- IMPORTANT: settings defaults: 
* simple and clean icons for hit and miss
- spirit of battleship?: outline of sunk ship (regardless, there will be sunk feedback)
* ship placement screen with each ship, option to swap to vertical
- mouseover will preview ship placement. ship is red for invalid placement, green for valid placement
- clear button to start over
- grayed out ship buttons (and rotate button) when ship or all ships are validly placed
* labeled grid (A-J, 0-9)
* upon ship sunk, overlay message briefly appears and fades ("ENEMY SHIP SUNK!")

## Nolan- Blank State
<ul>
     <li>Image Representation of a blank state:</li>
     <li><img src="https://github.com/cs361w2019-osu/sprint1-project-group-21/blob/master/images/BlankState.jpg"/></li>
     <li>The image above represents our blank state- This is what the user should see first when approaching our game</li>
     <li>The console on the left third of the page will provide a welcome message, including a link to pop up instructions 
     if the user chooses to read them</li>

     <li>The center of the screen will by default, display blank enemy and home battleship game boards<li>

     <li>Enemy ships and orientation will be shown, however the user does not know where they have been placed on the enemy board</li>

<li>The user will be presented with ships next to their board along with an orientation button, clear button, and a go button. The rotate button allows the user to rotate ships on the game board to their preferred coordinates (horizontally or vertically)</li>

<li>The clear button will remove the last known placement of a ship.  Continuing to hit clear will keep removing ships from the board until no more ships are remaining on the board</li>

<li>The go button will begin the game</li>

<li>The user can also select a difficulty if desired, however a general difficult setting will be used by default. Score calculations will vary depending on the difficulty.</li> 

<li>The settings button will provide the user with UI settings and preferences if they are inclined to change them</li>
</ul>
## Game Summary:

**Terms and Conditions** is a story-focused game centred around poking fun and bringing to light the harsh conditions workers at Amazon currently face. Through this dark game we wanted to focus on the sheer wealth gap between Jeff Bezos and his workers, and how the menial pay, mundane job and horrible work environment can impact on someone's live. Within this game you play as a Amazon pack-house worker, tasked with ensuring that every item that was ordered is present in the order's box, if everything is within the box you check correct otherwise you check incorrect. You are paid on a per box basis and are presented with a different real world scenario everyday. Each scenario has two options, one option requires money and the other often does not. The chosen option has an impact on what scenarios present themselves in the days following with the aim of the game being to survive for as long as possible within the game's harsh world.

## Current Implementation:
### Main Menu:
The main menu screen provides a play button and an options button, with pressing of the start button allowing the initiation of the game with a default name. The options button allows you to choose or change your character's name at any point during the game and also allows the player to reset the game allowing the player to start the game again.

### Lobby Menu:
The lobby screen displays general player statistics that change throughout the game including; the current balance of the player, how many days the player has worked and the net amount of packages the player has screened correctly. If playing for the first time default values of 0 are present. The "Main Menu" button displayed on this screen allows the player to return to the main menu and the "Go To Work" button launches the games main gameplay. After each 'workday' the player is displayed with this lobby screen and provided with their updated statistics, based on what occurred during the 'workday' and/or what scenario option the player chose.

### Main Gameplay Screen:
Currently main gameplay functions as described, with a image representation of what the box order should look like is presented to the player when pressing on the order summary, represented as a computer screen, showing the player what should be in the order box. When pressing on the closed box, displayed on the screen, the player is shown what is currently in the box associated with the order summary. Incorrect and correct buttons are present on the screen for the player to determine if the order summary and actual order contents are the same. Instant feedback is provided to the user upon pressing the chosen button on whether the player's assessment was correct or incorrect. The players currently have 30 seconds to gain as much money as they can by correctly assessing whether the order summary and correct contents match. Players are currently paid $5 per box, though this will have to be scaled along with the time allocated per round. Players lose money based on the amou

### Summary Display:
After the 'workday' has finished a display showing the amount of money earned throughout the day and how many boxes were correctly screened.

### Scenario Screen:
On this screen a scenario is displayed along with two buttons associated with two different 'fixes' to the given scenario. One option always requires a money though the other option is typically a free or cheaper option to the scenario. Scenarios only start being displayed to the user after the 3rd round.

### Current Play:
The game save is loaded at every main menu and autosaved at every lobby screen. The game currently functions so that if you are in debt (have a negative balance) for more than three turns you lose the game. The order item complexity is how complex the items in the box are (e.g. if they are plain items or if they have patterns on them) and whether or not they contain labels. Currently the game has only four levels of complexity, with them being listed in increasing order of complexity; plain items (items without pattern) labelled, plain items without labels, patterned items labelled and patterned items without labels. Another level of complexity that we added to the game was that the order size increases by 1 item for every 10 rounds.

### Debug Mode:
If you set your player name as "debug", in the lobby screen, main gameplay screen and scenario screen there is a button "vars", that allows you to change the game play variables, balance, pay rate (currently $5), order size, incorrect item chance, missing item chance and the order item complexity (how complex the game is) - plain items with labels, 

the order item complexity increases every 5 rounds up until it reaches its most complex level.

## Future Development:
### Graphical Design and UI:
The game currently runs with a very simple UI consisting of mostly text with a couple of buttons. For our beta implementation we would like to introduce a polished set of sprites and graphical changes, where items in our game will be manipulatable. This will add complexity to the game as now items will be visually compared to a list rather than simply comparing two lists.

### Cinematic and Scenario Generation:
At the moment selecting a choice in association with a scenario results in no effect, the buttons only end the cinematic. Starting with the beta, one of the main things that will make the game compelling is your scenario decision will matter and carry throughout the game. We plan to implement this by generating a tree structure (NB: not strictly binary), where the next tree level will be generated at the beginning of each cinematic. Cinematics can be generated ahead of time with a specific scenario being pre-generated and its opposing branch initialised, but with a null scenario that will be constructed upon arrival. For example, if you choose not to take your son to the doctors (a specific scenario given in the game) and save your money, the game will now set all of the left branches, that are two layers down, to gradually worsen your son's condition, so that there is a 50% chance that your short term decision will come back to affect you later in the story. In the aforementioned case the other branches of the tree, not already occupied, will be filled with cinematics with null scenarios to be filled in later.

### Gameplay Nuance:
Gameplay nuance is one of the core mechanics of this game. Throughout this game the gameplay will gradually increase in difficulty through the asinine implementation of rules to add difficulty, which will be done on a semi random basis. A set of rules will be implemented, added and explained in the corresponding round. For example, for one day blue items are able to be counted as red items, enabling the box to be correct if the list requires red items though only blue items are present in the box, but not the other way around. Order sizes will also increase in size, throughout the game to add another aspect of difficulty.

Between the increased difficulty at work and the pressure from the emotional challenges at home, driving you to attempt to earn more money in order to look after your family, our hope is the game will become increasingly compelling and highlight the poor treatment of workers in many large businesses such as amazon. To highlight this, many of our scenario choices will be harsh real life storylines. Upsetting facts about late stage capitalism and current events will be displayed between rounds.
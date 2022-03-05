(For reference) <br />
<br />
List: 

1. Add a player
2. Place Tile
3. Buy Shares
4. Sell Shares
5. Hold Shares
6. Trade Shares
7. Save Game
8. Load Game
9. End Turn (End Turn has the option to end game if conditions are met)
10. Quit Game

***

<br />

**_Acceptance Tests #1: Add Player_**

<br />

#1 <br />
**GIVEN:** There are no players <br />
**WHEN:** User attempts to add 1 player <br />
**THEN:** System create Player 1 <br />

#2 <br />
**GIVEN:** There are no players <br />
**WHEN:** User attempts to add 0 players. <br />
**THEN:** System will print an error message. <br />

#3 <br />
**GIVEN:** There is one player <br />
**WHEN:** User attempts to add another player <br />
**THEN:** System creates Player 2 <br />
***

<br />

_**Acceptance Tests #2: Place Tile**_

<br />

#1 <br />
**GIVEN:** The board is empty. <br />
**WHEN:** User attempts to place a tile. <br />
**THEN:** System will place a tile on board, making it an orphan tile. <br />

#2 <br />
**GIVEN:** There is a hotel chain. <br />
**WHEN:** User attempts to place a neighbor tile next to the hotel chain. <br />
**THEN:** Hotel chain will expand. <br />

#3 <br />
**GIVEN:** There are two safe hotel chains. <br />
**WHEN:** User attempts to place a tile to merge chains. <br />
**THEN:** System will warn the player of the illegal move and will not allow tile to be placed. <br />
***

<br />

_**Acceptance Test #3: Buy Shares**_

<br />

#1 <br />
**GIVEN:** Player has placed tile. <br />
**WHEN:** Player attempts to buy shares. <br />
**THEN:** System will allow player to buy up to three shares. <br />

#2 <br />
**GIVEN:** Player has placed a tile. <br />
**WHEN:** Player attempts to buy shares of a hotel that does not have a chain. <br />
**THEN:** System will tell the player that you cannot buy shares from a hotel that does not have a chain yet. <br />

#3 <br />
**GIVEN:** Player has not placed a tile. <br />
**WHEN:** Player attempts to buy shares. <br />
**THEN:** System will alert the player that they must first place a tile to buy shares. <br />
***

<br />


_**Acceptance Tests #4: Sell Shares**_

<br />

#1 <br />
**GIVEN:** A merge is in progress. <br />
**WHEN:** A player attempts to sell defunct shares. <br />
**THEN:** System will pay the player using money from the bank. <br />

#2 <br />
**GIVEN:** A merge is not in progress. <br />
**WHEN:** A player attempts to sell defunct shares. <br />
**THEN:** System will alert the player that they cannot sell shares unless a merge occurs. <br />

#3 <br />
**GIVEN:** A merge is in progress. <br />
**WHEN:** A player attempts to purchase a share. <br />
**THEN:** System will alert the player that they must either hold, sell, or trade their shares. <br />
***

<br />

_**Acceptance Tests #5: Hold Shares**_

<br />

#1 <br />
**GIVEN:** A merge is in progress. <br />
**WHEN:** A player attempts to hold their shares. <br />
**THEN:** The player does not lose any shares for the defunct hotel chain. <br />

#2 <br />
**GIVEN:** A merge is not in progress. <br />
**WHEN:** A player attempts to hold their shares. <br />
**THEN:** System will alert the player that a merge must be in progress in order to hold shares. <br />

#3 <br />
**GIVEN:** A merge is in progress. <br />
**WHEN:** A player attempts to hold shares if they have none. <br />
**THEN:** System will alert the player that they have no shares to hold. <br />
***

<br />

**_Acceptance Tests #6: Trade Shares_**

<br />

#1 <br />
**GIVEN:** A merge is in progress. <br />
**WHEN:** A player attempts to trade defunct shares. <br />
**THEN:** System will have the bank take the shares and give the player half the amount of shares of the new chain. <br />

#2 <br />
**GIVEN:** A merge is not in progress. <br />
**WHEN:** A player attempts to trade defunct shares. <br />
**THEN:** System will alert the player that they cannot trade shares unless there is a merge in progress. <br />

#3 <br />
**GIVEN:** A merge is in progress. <br />
**AND:** The bank does not have enough shares to provide. <br />
**WHEN:** A player attempts to trade defunct shares. <br />
**THEN:** System will give the player the shares that remain, instead of half of their trade amount. <br />
***

<br />

_**Acceptance Tests #7: Save Game**_

<br />

#1 <br />
**GIVEN:** A player does not want to play anymore.<br />
**AND:** The player wants to keep their progress. <br />
**WHEN:** The player attempts to save their game. <br />
**THEN:** System will print a message saying that the save was successful. <br />

#2 <br />
**GIVEN:** The player wants to save their game. <br />
**AND:** The player closes the program before the save completes. <br />
**WHEN:** The player attempts to save their game. <br />
**THEN:** The game will not properly save to a file. <br />

#3 <br />
**GIVEN:** A player wants to save their game. <br />
**AND:** They forget to save. <br />
**WHEN:** The player attempts to close their game. <br />
**THEN:** The system will not record their progress. <br />
***

<br />

**_Acceptance Tests #8: Load Game_**

<br />

#1 <br />
**GIVEN:** A player wants to load their previous game. <br />
**AND:** There is no saved data. <br />
**WHEN:** The player attempts to load a game. <br />
**THEN:** The system will alert the player that there is no saved data. <br />

#2 <br />
**GIVEN:** A player wants to load their previous game. <br />
**AND:** There is a save. <br />
**WHEN:** The player attempts to load a game. <br />
**THEN:** System will load from the previous save point and the game will continue. <br />

#3 <br />
**GIVEN:** A player wants to load a previous game. <br />
**AND:** There was a problem during the save process. <br />
**WHEN:** The player attempts to load a game. <br />
**THEN:** System will alert the player that there was an error loading game progress. <br />
***

<br />

_**Acceptance Tests #9: End Turn**_

<br />

#1 <br />
**GIVEN:** A player is ready to end their turn. <br />
**WHEN:** A player attempts to end their turn. <br />
**THEN:** System will move to the next player and prompt them that it is now their turn. <br />

#2 <br />
**GIVEN:** A player is ready to end their turn. <br />
**AND:** The end conditions have not been met. <br />
**WHEN:** A player attempts to end the game instead. (The player has an option to end the game at the end of their turn.) <br />
**THEN:** System will alert the player that the end conditions have not been met and then lists the end conditions. <br />

#3 <br />
**GIVEN:** A player is ready to end their turn. <br />
**AND:** The bank does not have more than 6 tiles. <br />
**WHEN:** A player attempts to end their turn. <br />
**THEN:** System will give the player the rest of the tiles it has. 
***

<br />

_**Acceptance Tests #10: Quit Game**_

<br />

#1 <br />
**GIVEN:** A player wants to quit the game. <br />
**AND:** The player exits without saving. <br />
**WHEN:** The player attempts to quit the game. <br />
**THEN:** The game will close without saving. <br />

#2 <br />
**GIVEN:** A player wants to quit the game. <br />
**AND:** The player chooses to save and then exit. <br />
**WHEN:** The player attempts to quit the game. <br />
**THEN:** The game will save and then the game will close. <br />

#3 <br />
**GIVEN:** A player wants to quit the game. <br />
**BUT:** The player decides they want to keep playing instead. <br />
**AND:** The player cancels their exit choice. <br />
**WHEN:** The player attempts to resume the game. <br />
**THEN:** The game will continue from that point. <br />
*** 

<br />

**END OF USE CASE TESTS**






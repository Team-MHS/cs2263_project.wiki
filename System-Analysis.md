Use Case List: 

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

<br />
<br />

***

**1: Use Case for Add Player**



| Actions performed by Player               | Responses from the system                                                  |
|-------------------------------------------|----------------------------------------------------------------------------|
| 1. Game starts running                       |                                                                            |
| 2. Player clicks Add Players                 |                                                                            |
|                                           | 3. System asks for the number of players                                      |
| 4. Player enters the number of players (>=2) |                                                                            |
|                                           | 5. System generates unique identifiers for players (Player 1, Player 2, etc.) |
|                                           | 6. Game begins                                                                |

***
<br />
<br />

**2: Use Case for Place Tile**

| Actions Performed by Player 1 or 2…                                                   | Response from the system                                                                                                        |
|---------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| 1. Player clicks Place Tile                                                           |                                                                                                                                 |
|                                                                                       | 2. System prompts the player to choose where to place a tile.                                                                   |
| 3. Player picks a spot on the board to place their tile.                              |                                                                                                                                 |
|                                                                                       | 4. System checks to see if the tile has neighbors. If not it becomes an orphaned tile.                                          |
|                                                                                       | 5. If the tile has orphaned neighbor tiles, a new hotel chain will be founded.                                                  |
|                                                                                       | 6. If the tiles neighbors are members of a hotel chain, the tile will extend the hotel chain and its future neighbors will too. |
|                                                                                       | 7. If the tile connects two different hotel chains, a merge will commence.                                                      |
|                                                                                       | 8. System checks to see if the tile would merge two or more “safe” chains, this is an illegal move.                             |
| 9. If the player cannot place a tile, they can then choose which shares to purchase.  |                                                                                                                                 |
|                                                                                       |  10. Place tile closes after confirmation message.                                                                              |

<br />
<br />

***

**3: Use Case for Buy Shares**

| Actions Performed by Player 1 or 2 …                    | Response from the system                                               |
|---------------------------------------------------------|------------------------------------------------------------------------|
| 1. Player has placed a tile                             |                                                                        |
| 2. Player clicks Buy Shares                             |                                                                        |
| 3. Player selects which Hotel Chain to buy shares from. |                                                                        |
|                                                         | 4. System checks to see if the hotel has a current chain on the board. |
|                                                         | 5. System shows available hotel stocks to buy                          |
| 6. Player buys up to 3 stocks.                          |                                                                        |
|                                                         | 7. Buy Shares closes after a confirmation message.                     |

<br />
<br />

*** 

**4: Use Case for Sell Shares**

| Actions Performed by Player 1 or 2 …                                    | Response from the system                                              |
|-------------------------------------------------------------------------|-----------------------------------------------------------------------|
|  1. During a merge, a player can decide to sell some shares of a chain. |                                                                       |
| 2. Player clicks Sell Shares during a merge                             |                                                                       |
|                                                                         | 3. System takes money from the bank and distributes it to the player. |
|                                                                         | 4. Merge is resolved for this turn and Sell Shares is closed.         |

<br />
<br />

***

**5: Use Case for Hold Shares**

| Actions Performed by Player 1 or 2 …                                                                                                | Response from the system                                      |
|-------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------|
| 1. During a merge, a player can decide to hold their shares for the defunct chain in hopes that it gets reformed later in the game. |                                                               |
| 2. Player clicks Hold Shares during a merge                                                                                         |                                                               |
|                                                                                                                                     | 3. Merge is resolved for this turn and Hold Shares is closed. |

<br />
<br />

***

**6: Use Case for Trade Shares**

| Actions Performed by Player 1 or 2 …                                                                                                                             | Response from the system                                                     |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------|
| 1. During a merge, a player can choose to trade in their shares of the defunct chain to the bank for half the amount of shares of the new chain that was formed. |                                                                              |
| 2. Player clicks Trade Shares during a merge.                                                                                                                    |                                                                              |
|                                                                                                                                                                  | 3. System checks to see if the bank has enough shares to give to the player. |
|                                                                                                                                                                  | 4. Merge is resolved for this turn and Trade Shares is closed.               |

<br />
<br />

***

**7: Use Case for Save Game**

| Actions Performed by Player 1 or 2 …                                           | Response from the system                 |
|--------------------------------------------------------------------------------|------------------------------------------|
| 1. Any time during the game, Player 1 can save the game at its current point.  |                                          |
| 2. Player clicks Save Game                                                     |                                          |
|                                                                                | 3. System saves game progress to a file. |
|                                                                                | 4. Save Game is closed.                  |

<br />
<br />

***


**8: Use Case for Load Game**

| Actions Performed by Player 1 or 2 …                                       | Response from the system                                      |
|----------------------------------------------------------------------------|---------------------------------------------------------------|
| 1. When the player starts a new game, they can load a previous save game.  |                                                               |
| 2. Player clicks Load Game                                                 |                                                               |
|                                                                            | 3. System checks to see if there are any saved games.         |
|                                                                            | 4. System loads the most recent saved game.                   |
|                                                                            | 5. Load Game is closed and the game resumes from save point.  |

<br />
<br />

***

**9: Use Case for End Turn**

| Actions Performed by Player 1 or 2 …                       | Response from the system                                                                                           |
|------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| 1. Player clicks End Turn                                  |                                                                                                                    |
|                                                            | 2. System discards players ‘dead’ tiles. (Dead tiles cannot be played because they would merge safe hotel chains.) |
|                                                            | 3. System randomly distributes 6 tiles to the player or distributes until there are no more tiles.                 |
|                                                            | 4. System checks to see if a hotel chain with more than 41 tiles exists.                                           |
|                                                            | 5. System checks to see if all hotel chains are safe.                                                              |
|                                                            | 6. If step 4 or 5 are true, the player has the option to end the game.                                             |
| 7. Player can choose to End the game or continue playing.  |                                                                                                                    |

<br />
<br />

***

**10: Use Case for Quit Game**

| Actions Performed by Player 1 or 2 … | Response from the system                                                                                                       |
|--------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| 1. Player clicks quit game.          |                                                                                                                                |
|                                      | 2. System prompts player to see if they would like to save their game.                                                         |
| 3. Player selects either yes or no.  |                                                                                                                                |
|                                      | 4. Depending on choice, a save point can be created, and then the game will close or the game will just close without saving.  |


<br />
<br />
<br />
<br />

***

**_The next section will showcase our use case diagram:_** 

<br />

![Use Case Diagram (1)](https://user-images.githubusercontent.com/98442060/156860316-cdc738c7-f4e2-4172-81af-8bdc6b3311f0.png)

***



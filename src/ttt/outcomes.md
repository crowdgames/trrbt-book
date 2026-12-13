# Ending A Program With Outcomes

If you've been focusing on the message the editor prints when a program finishes, you'll see it says that the game ends in a "stalemate". This means the program has ended with no
discernable winner or loser.

![Our last chapter's program that ended in a stalemate](images/outcomes1.png)

A stalemate is one of the four types of outcomes for a TRRBT program. It signifies that the program did not end via an *outcome node*.
The other three are **tie**, **win** and **lose**. If you look at the node list, you'll see that all of these are the names of nodes in red:

![The outcome nodes on the node list](images/outcomes2.png)

You can click on the help buttons for their descriptions, but they all function similarly to the control node `none`. They will run their children in order and if one succeeds, they will end the game with their outcome.
- `win` will end a program as a win with its associated Player ID
- `lose` will end a program as a lose with its associated Player ID
- `tie` has no Player ID, and will end the game in a stalemate

For Tic Tac Toe, we'll only need to use `win` and `tie`. First, add a `win` node after our `player-choice` node with the same Player ID. Then put a `match` node under that with a row of X's:

![Added win node](images/outcomes3.png)

Recall that `match` nodes check the board for their pattern, and will result in a success if found. 
If you place this row of X's, you'll see the game will end with the outcome of
Player ID X winning:

![Successful](images/outcomes4.png)

Now let's add the other possible win matches:

![Other patterns](images/outcomes5.png)

*Recall that the character "." will accept any string at a cell*

Run the program again, and you'll see that if you make these matches the game will end in a win. Now we need to account for when player's *tie* in Tic Tac Toe by adding
a `tie` node. Add another child to the `loop-until-all-fail` after our `win` node. Under the `tie` node we'll add a `none` and then under that another `match`:

![Added tie branch](images/outcomes6.png)

In the programs current stage it not possible to cause a tie, but will be useful when we introduce the second player.

## Adding A Second Player

In the rules of Tic Tac Toe, each player performs exactly the same task. With Player X's code, we could copy it and replace every instance of X with O. Then we would have our second player.
However, this is repetitive and we are programmers! It would be better to have a shorter way to express this subtree with X and O swapped. Fortunately TRRBT does have a way to do this, and that is **transforms**.

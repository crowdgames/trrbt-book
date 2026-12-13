# Player Rewrites

In this chapter, we'll begin by making the foundation of what will become tic-tac-toe. We'll also see how players can interact with the board and perform rewrites themselves.

To start, create this tree. An order node with a `set-board` of a 3x3 grid of underscores:

![Base Tree](images/ttt1.png)

Great, we have our board for Tic Tac Toe. Now we need to create a loop so our players can take turns marking spots. We're going to add another node after the `set-board` under
`order`, called `loop-until-all-fail`. We'll also give it a node ID `gameloop`:

![Base Tree + loop](images/ttt2.png)

You can click the help button in the editor for a similar description, but `loop-until-all-fail` will keep rerunning its branches in order until all of its children result in failures. When a `loop-until-all-fail` finishes, it will only result in a success if one of its children succeeded at least once.

Next add two more nodes. `player-choice`, and then under that a `rewrite` node:

![Basic Player Choice Loop](images/ttt3.png)

*Make sure you set the `player-choice` node's player-ID field to be X, this keeps track of which player makes which moves*

## `player-choice` And `rewrite`

`player-choice` is a special node. It is how all TRRBT games interface with a player's input. The node itself has one unique field, **Player ID**. Player ID's are strings in TRRBT
meant to tell the program who wins or loses when it reaches an outcome. 

The node is also only allowed to have one type of node as its children, `rewrite`. When the time comes for `player-choice` node to perform its task, it will collect all possible rewrites on the board and wait for the player to make a choice. In our case, there is only one rewrite we can make. A player choice will fail if there are no possible rewrites for it to make, it will result in a failure. Otherwise it results in a success once a player makes their choice.

If you run the game, you can click all the blank tiles on the board until it is filled. After all tiles are filled, the `player-choice` will fail and the `loop-until-all-fail` will terminate. Thus the game ends.

## Conclusion

Now you know how `player-choice` nodes work. Our next step is to add a way for our player to win if we match a line. To do that, you'll learn how to use Outcome nodes.


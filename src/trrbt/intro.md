# The TRRBT Programming Language

TRRBT is a programming language developed at Northeastern University. Its purpose is to create games that function on tiled grids in a simple expressive grammar.

In its current version designers have used TRRBT to implement a variety of games from classic board games to full roguelikes.
Examples include:
- [Tic-Tac-Toe](https://crowdgames.github.io/trrbt/edengine.html#tic-tac-toe)
- [Checkers](https://crowdgames.github.io/trrbt/edengine.html#checkers)
- [Connect-Four](https://crowdgames.github.io/trrbt/edengine.html#connect_four-text)
- [Sokoban](https://crowdgames.github.io/trrbt/edengine.html#sokoban~level1)
- [Minesweeper](https://crowdgames.github.io/trrbt/edengine.html#sweeper)
- [Trogue](https://crowdgames.github.io/trrbt/edengine.html#trogue)
- Etc.

This section of the book intends to show how to program with TRRBT with [the editor](https://crowdgames.github.io/trrbt/edengine.html).

## Behavior Trees

The basic concept of a behavior tree is a flowing graph structure. The tree has **control nodes** that manage the tree's execution, and **execution nodes** that perform tasks.
. When a node finishes its task, it will return a *result* indicating if it *succeeded* or *failed*.

![Example with none node](images/example1.png)

Above is an example TRRBT program. The `none` node is a control node that will run each of its children in order. It will continue running its children as each of them fail, but quit if one of them succeeds. Each of its children are `match` nodes that will perform the task of looking for their contained patterns on the board (don't worry what boards or patterns are yet). Once they perform their task, they'll return a result to their parent.

![None's children returning success or failure to its parent](images/example1_bt_function.png)

This is the core functionality of behavior trees and how TRRBT programs decide which nodes to run in what order. There is plenty more that this book leaves out, but if you are interested you can find more [here](https://en.wikipedia.org/wiki/Behavior_tree_(artificial_intelligence,_robotics_and_control)).

## The Board, Patterns, and Rewrite Rules

For every tiled game, there is a **board**. The board is where tiles live and move around. Every TRRBT program runs with a single board, and will rewrite what is on it throughout the course of the program.

TRRBT's nodes are meant to read/write this board as part of their tasks as the behavior tree manages the execution of the program. The nodes that interact with the board use a 
special data type called **patterns** to execute their tasks.

### Patterns

Patterns are core to how TRRBT programs work. The board itself is a pattern, and patterns are littered throughout TRRBT programs as fields of nodes so that they may interact with the board. They are key-value data structures, where the keys are **layer names** and their respective values are **2-Dimensional Arrays of Strings**.

![Example Pattern Via set-board](images/example2.png)

Above is an example of a pattern with multiple layers in the editor. Here we have a pattern with three layers: `main`, `other`, and `last`. Each with a 2D grid separated by spaces.
This example uses the node `set-board`, which will copy the node's value and assign it to be the program's board.

TRRBT patterns accept most strings as valid tiles but has a few exceptions:
- ` `: Space characters denote a separation in the grid. No tile can contain a space because they are not considered tiles
- `.`: A special character that acts as a catchall when comparing patterns.

Sometimes you won't need to use layers. A single layer pattern will always have the default layer name `main`, and looks like so in the editor:

![Example Pattern With One Layer](images/example3.png)

Patterns have a few invariants regarding the data they hold. First is that all layers in a pattern must be the same width and height in tiles. 

Patterns are TRRBT's most important piece of data. They can be compared to make decisions, and later on we'll see how they can be transformed.

### Rewrite Rules

TRRBT's only mutable data is the board. We've seen how it's mutated by reassigning the whole board with `set-board`, but for games we need to rewrite specific parts of it.
In the editor's list of nodes are a specific set of green ones.

![List of rewrite nodes](images/rewrite-nodes-list.png)

On it you'll see `set-board`. These are the *rewrite nodes*. They are capable of mutating the boards with the patterns they're provided. This chapter won't explain them all, but the editor provides all their descriptions if you're curious. We will focus on `rewrite`.

![set-board with a rewrite](images/example4.png)

Above is a simple example of the tree. We begin with a 3x3 board of `X`'s that we assign with `set-board`. After that task completes, the `order` node will advance to the next child
`rewrite`. 

`rewrite` is similar to `set-board`, but it has two patterns instead of one. `rewrite` works by finding all matches of its left-hand pattern on the board, then picking a random one to rewrite with its right hand side. Unlike `set-board`, it only rewrites part of the board. If you run this program in the editor, you'll see it rewrites a random X on our board 
every time.

## Conclusion

By now you should understand to the most basic parts of TRRBT programming. Next chapter, you'll learn how to use the editor to build your trees and play your games with a simple hello world program. Then after that, you'll create your first game: a *two-player version of tic-tac-toe*.

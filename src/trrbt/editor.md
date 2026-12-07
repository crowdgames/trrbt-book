# Writing TRRBT Programs With The Editor

![Base Editor Example](images/editor1.png)

The editor is available [here](https://crowdgames.github.io/trrbt/edengine.html)

## Editor Anatomy

The left column is the *tree view*. The one above is the untransformed tree and below that is its counterpart the transformed tree.
Later on you'll learn what transforms are and how to use them, but for now you only need to focus on the *untransformed tree* to write your games.

The middle column is the *inspector*. You can edit information about the game like its title and description (Fields named **Game Title** and **Game Description**).
It also features buttons to export your programs to JSON, save your game to your browser locally, and undo/redo actions. 

Below the game fields is the *node inspector*. If you click on a node in the untransformed tree, you can edit its fields. By default every node has a **Node ID** and **comment**. 
Comments have the same purpose as they do in regular code, but node IDs are used by some nodes to reference others in the program to function. Other node types can have more
fields, some including the patterns we talked about before.

Under the node's fields, if you have a node selected, you'll see a list of all the TRRBT nodes. These help you add new nodes to the tree, and the question mark buttons will pull up
a description of what the node does.

Finally, the right column is the *game view*. Here you have a set of buttons that can help you start and step through your program. To run your program, press **restart**. By default nothing will happen, but you'll see that the game ends in a stalemate.

If you're curious about anything specific in the editor, you can hover over a button for a tool tip.

## Building The Tree
A default TRRBT program will start with a single `order` node as its root. Click this node to select it, and you'll see the list of available TRRBT nodes.

We'll begin by recreating the tree from the "Rewrite Rules" section from the last chapter. First, we need to add a `set-board` node to populate the board. 

![Highlighted set-board arrow button](images/editor2.png)

Click the down-arrow button next to `set-board` and you will see it be added to the untransformed tree. Then you may select it and view its fields.

![Selected new set-board](images/editor4.png)

Now we're going to create our initial board in the `pattern` field with the pattern editor.

## Writing Patterns
Patterns are written like 2D grids. Cells are strings separated by spaces, so every block of text separated by a space is its own individual cell. Each row is separated by a newline.

![Empty Pattern Editor](images/pattern_editor1.png)

Now write a 2D 3x3 grid of X's, and you'll see it reflect in the editor.

![Pattern Editor with X's](images/pattern_editor2.png)

When you write patterns like this, layers are elided. The elided layer will always be named `main`. However, some games will need multiple layers so we're going to edit our 
hello world a little to learn how to write patterns with multiple layers.

### Multi-Layer Patterns
To add multiple layers to a pattern, you need a single row with an identifier delimited by spaces. Say we want to create another layer on our board called `other`, we'd do this by writing the pattern like so:

![Example of adding multiple layers in the pattern editor](images/pattern_editor3.png)

It's important to note that you must name all your layers when writing a multi-layer pattern in the pattern editor. You'll also see as you write an error saying that patterns need to be the same size. Once you finish this, you'll see it in the tree view.

![Multi-layer set-board in the editor](images/pattern_editor4.png)

## Running The Program
Our current tree is enough to run a full program with a board. To run your program, click **restart** in the game view.

![Highlighted game view restart button](images/game_view1.png)

Once you run your program you'll see this:

![Ran program](images/game_view2.png)

The two toggle buttons below with the layer names allow you to toggle the visibility of each layer in your game. The underscore toggles toggle whether you want the editor to skip
drawing underscores (which are idiomatically considered blank spaces in TRRBT) or show them on your layer.

## Final Hello World Steps

Finally, we'll at the rewrite to finish this example. Select the `order` node again, and you'll see the new node options have a couple of new buttons.

![Extra tree-building buttons](images/editor5.png)

These new buttons will help you specify where to put this new node relative to your other nodes. The left arrow will put the new node at the start of the node's children, and the right arrow will place it at the end.

We'll add a `rewrite` node after our `set-board`, so click the right-arrow button.

![After adding rewrite](images/editor6.png)

`rewrite` nodes have two pattern fields. The pattern named `LEFT` will be searched for on the board and a random match will be rewritten with the pattern under `RIGHT`. So we're just going to add patterns that replace X and O on each layer with an underscore.

![Rewrite Patterns Added](images/editor7.png)

Now, every time you run the game, a random cell on the board will be rewritten and your program will end.

![Rewrite applied](images/editor8.png)

## Conclusion

By now, you should understand how to build a TRRBT tree in the editor and run your game. There are other features that we haven't covered (i.e. rearranging the tree) but you can hover over buttons for help text to understand what they do. For our next chapter, we are going to create a real game by remaking tic-tac-toe for 2 players.

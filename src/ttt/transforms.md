# Simplifying The Tree With Transform Nodes

Transform nodes are special nodes that don't perform tasks but rather *transform* the behavior tree.
They can create new nodes in the tree and modify properties from existing nodes in the untransformed tree.

On the node list, they have grey icons:

![The Transform Nodes In The Node List](images/transforms1.png)

For Tic Tac Toe, we'll only need three of these. `group`, `swap-chars`, and `copy-subtree`.

## Making A Second Player With Transform Nodes

To make Player O, we just need to copy the section of the tree under `gameloop` and replace all instances of X with O.
To do this, we'll use `copy-subtree` to copy a node via its Node ID at another point in the tree. The subtree we want to copy is all the nodes
under `gameloop`, so we'll need to group them all together. We'll use the transform node `group`, which will just let us mark a section of the tree with a Node ID.

Select `gameloop` and click the down arrow button next to `group` in the node list. Make sure you set the Node ID of this node to be `ply`:

![Group Down Arrow Button](images/transforms2.png)

![Added Group Node to Tree](images/transforms3.png)

Next add a `swap-chars` node after our group node, set its properties **what** to X and **with** to O. Then under that add a `copy-subtree` and set its **target ID** property to `ply`:

![Added group, swap-chars and copy-subtree](images/transforms4.png)

*Here the nodes under `group` are folded. You can do this in the editor by clicking on your selected node*

## Viewing The Transformed Tree

In the editor under the untransformed tree editor, you'll see another view of the tree labelled *transformed tree*. Here you can see the effects of your transforms and the trees that they produce. In the case of our program, it now looks like this:

![First view of the transformed tree](images/transforms5.png)

We'll see our original `ply` group with Player X's code:

![Zoom in on original ply group](images/transforms6.png)

Then next to that, you'll see the results of `swap-chars` and `copy-subtree`:

![Zoom in on O ply group](images/transforms7.png)

## Order Of Application For Transforms
Transforms are applied from the furthest extents of the tree to the innermost. So here, `copy-subtree` copied `ply`, then
`swap-chars` swapped every X with an O throughout all those nodes.

In the interest of shortening things, we can also shorten the code in our `win` condition with some new transforms. First, return to the untransformed tree and remove every `match` 
node under `win` except the first:

![Deleted the transformable matches](images/transforms8.png)

Now, we're going to add a `slant` node above the original `match`.
This node will create a slanted version of our pattern, where every column is shifted into a top-left to bottom-right slant:

![Added slant transform](images/transforms9.png)

Here we can see that we've added a new slanted node to the tree while keeping our original. If you look at the properties of the slant node, you'll find one called **remove original**:

![Slant property inspector](images/transforms10.png)

If you set it to true, the transformed tree will have the transformed version instead of the original:

![Slant remorig set to true](images/transforms11.png)

We will keep it set to false however.

Finally, we need the rotated versions of both of these `match` nodes, so we'll add another transform `rotate-90` as the parent of `slant`:

![Added rotate-90](images/transforms12.png)

Here the transform is applied to all of the resulting nodes from the transform closer to the leaves of the tree. With transforms, we're able to express nodes with patterns and characters much more simply than having to write them all ourselves.

## Conclusion

That's it! You have a full two-player game of Tic Tac Toe written with a little tree. Congratulations on writing your first TRRBT program!

In the next chapter, we'll learn Scoph, the embeddable TRRBT interpreter. You can use it either as a rust crate or C library by reading each method's respective chapters. 
Happy coding!

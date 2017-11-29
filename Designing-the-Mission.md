We're going to start by making a folder to hold all data related to our mission. Remember that the mission is the directed graph which determines the general challengers a player will face in our dungeon.

![](https://user-images.githubusercontent.com/2058763/33354156-4977bf42-d466-11e7-88aa-274cd4b75f01.png)

We're going to be creating a simple dungeon:

![](https://user-images.githubusercontent.com/2058763/33354394-9c42c5a4-d467-11e7-9261-a0156a20666c.png)

The player will start in the entrance room. They then find a key, which they can use to open a lock, which reveals the ending room. The double lines connecting the lock room to the ending room means that the ending room has a "tight coupling" to the lock room -- the ending room will come directly after the lock room, and won't be placed next to the entrance room or anywhere else.

Here's a couple of potential room combinations:

![](https://user-images.githubusercontent.com/2058763/33354490-08c3ccb4-d468-11e7-8c8c-2702950fed02.png)

There are a few more than this, but you can see that the lock room can be placed next to either the key or the entrance room. Once you start getting into more complex dungeons, the possibilities grow exponentially. For the purposes of this tutorial, however, we're going to keep things simple.

Mission generation uses simple grammars to determine what the mission should look like. These grammars take a node and replace it with a different node, or a string of nodes. Here's what we'll be making for our mission:

![](https://user-images.githubusercontent.com/2058763/33354701-f73cafaa-d468-11e7-894c-a77c58a998c2.png)

Square nodes are "non-terminal" nodes -- they don't have any rooms associated with them, and are simply there to serve as the beginnings of replacement rules. Circle nodes are nodes which will eventually have a room associated with them, which will be selected from a list of rooms the designer provides.

For right now, we're only going to keep one simple replacement. However, you can see [Figure 4 of the source paper this generator is designed around](https://pdfs.semanticscholar.org/5716/8efaa56e7ee7742444a56c683e77738146cb.pdf) as an example of more complex replacement rules, and Figure 5 for an example of a generated mission from those rules. Combined with the exponentially-growing ways of placing rooms as well as potentially dozens of unique rooms that could be placed in a single node, this makes every single dungeon have a completely unique layout.

But back to Unreal!

## Creating the Mission Symbols

This system uses a class called a `Dungeon Mission Symbol` as its way of representing these nodes. This class inherits from Unreal's `Data Asset` class, so you have a physical file describing each node (as opposed to a struct or what have you).

We'll start by right-clicking inside of that Mission folder we created earlier, then clicking on Miscellaneous->Data Asset.

![](https://user-images.githubusercontent.com/2058763/33354995-60a6f760-d46a-11e7-9d53-a7b23636c50d.png)

From here, find `Dungeon Mission Symbol` and select it as the class for our Data Asset. Name it "Entrance".

![](https://user-images.githubusercontent.com/2058763/33355034-8cc17028-d46a-11e7-9e7d-ab67b24ea101.png)
![](https://user-images.githubusercontent.com/2058763/33355067-aeeb6064-d46a-11e7-8e32-4eae51a8a191.png)

We're going to make a few adjustments to the properties of our node. Double-click on it to open it up, then go ahead and check "Is Terminal Node" and enter a description for this node (here, I named it "Entrance").

![](https://user-images.githubusercontent.com/2058763/33355093-d7fb6562-d46a-11e7-805f-1fef6721b828.png)

Repeat this 3 more times for the rest of our terminal nodes:

![](https://user-images.githubusercontent.com/2058763/33355159-1cf97eec-d46b-11e7-8652-596aec6368a1.png)

Then do it once more for the starting node (the node that we'll be replacing with our dungeon graph). This time, we're leaving "Is Terminal Node" unchecked.

![](https://user-images.githubusercontent.com/2058763/33355222-6c9661ea-d46b-11e7-9e7b-447cf115b88e.png)

That does it for all the nodes we're going to need. All our data assets share the same thumbnails, so I'm going to move these ones into a separate folder, "Symbols", so that way we can find them again later. If you'd like, you can also preface their filename with S_ (or whatever you'd like), similar to how Static Meshes are SM_ and Materials are M_.

![](https://user-images.githubusercontent.com/2058763/33355335-e73e0344-d46b-11e7-8e3c-3664df91212e.png)

Next step: [[Making the Tile Replacement Rules]]

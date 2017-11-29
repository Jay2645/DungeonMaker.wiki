This Dungeon Generator is mainly inspired by the article "[Adventures in Level Design: Generating Missions and Spaces for Action Adventure Games](https://pdfs.semanticscholar.org/5716/8efaa56e7ee7742444a56c683e77738146cb.pdf)" (PDF), which details the high-level overview of how the **Mission** vs the **Space** works.

Essentially, it boils down to splitting dungeon generation into 2 parts:

* The Mission generates a singly-linked list of nodes. Each one of these nodes will get linked to a Room in the dungeon Space, with rooms earlier in the linked list guaranteed to be accessible somewhere before rooms later in the list. Some nodes are "tightly-coupled" to each other, indicating that they have a special relationship with one another (placing treasure after defeating a boss, for example). 

* The Space is the actual physical representation of the Mission. This takes the Mission graph generated above and translates it into physical space. This is defined by the implementation of the `Dungeon Mission Space Handler` -- at the moment, only one `Dungeon Mission Space Handler` is defined, which chooses an already-generated room at random when it comes time to generate a new room. The end result is a maze-like dungeon with lots of branches and dead ends.

Now that you have a general idea of what's going on, let's jump right in with a [[Dungeon Generation Tutorial]]!
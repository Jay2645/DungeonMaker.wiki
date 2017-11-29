# Output Rules

We're going to start by creating another folder to keep us organized, "Output Rules". This will contain all the rules on the right hand side of our eventual replacements. For the purposes of this tutorial, we're just going to have a single output rule, but you can (and should) make tons of these to create varied dungeon missions.

![](https://user-images.githubusercontent.com/2058763/33355610-043a90e2-d46d-11e7-974c-d2f5d855945c.png)

I also just noticed that this whole time I've been working inside of the "First Person" folder instead of the content folder. I'll rearrange the folders behind the scenes to fix this, simply for the sake of my OCD rather than anything else.

Continuing on, we're going to make a new Data Asset, just like we did last time by right-clicking and going Miscellaneous->Data Asset. This time, we're going to create a `Dungeon Mission Output Grammar`. 

![](https://user-images.githubusercontent.com/2058763/33355684-5c6467d4-d46d-11e7-97bd-9a1c1f1c16ec.png)

This is (unfortunately) one of the most complex aspects about the whole system, simply because of the possibility for cycles, diverging and converging paths, etc. If you screw it up, the editor will probably crash. Eventually, I'd like to make a custom graph editor for this, but documentation on doing so is very poor and lacking, so for now we'll have to make do.

We're going to start by defining the "Head" node. This will be the node that gets "attached" to the rest of the graph, taking the place of the non-terminal node on the left-hand side of the replacement rule. We're going to define the symbol as the Entrance node we made earlier.

![](https://user-images.githubusercontent.com/2058763/33355770-bcb99000-d46d-11e7-82a3-b2ab00521f48.png)

Now we need to set the ID. The numbering here starts at 1 (not 0), [following the convention from the source article](https://pdfs.semanticscholar.org/5716/8efaa56e7ee7742444a56c683e77738146cb.pdf). Since symbols can change, the ID is how we keep track of which node is where. If the left-hand rule had 2 nodes associated with it instead of just one, the "last" symbol (where you would rejoin the existing graph) should have an ID of 2 -- again, in keeping with the convention defined in the source article.

![](https://user-images.githubusercontent.com/2058763/33355985-d03baf72-d46e-11e7-898d-c30869553db4.png)

Now, we need to start building the chain. We'll start by copying over the head node we made earlier -- I've minimized the old one, since we don't need to work with it anymore.

![](https://user-images.githubusercontent.com/2058763/33356061-39b2f960-d46f-11e7-9aef-006669234f07.png)

Now we need to start defining the children of this node. Going back to that graph we made last time, the entrance node will only have one child -- a Key node. Let's go ahead and set up the Key as the child of the Entrance node.

![](https://user-images.githubusercontent.com/2058763/33356149-bff8b35c-d46f-11e7-889f-7da4801aeba2.png)

Now we need to make the next link in the chain -- our Key. This should match that child we just made ***EXACTLY***. Even a small deviation will make the generator break and crash the whole editor, potentially causing you to lose unsaved work.

![](https://user-images.githubusercontent.com/2058763/33356168-e48027c8-d46f-11e7-95b9-304bf34a4944.png)

Now to make the child of that Key -- the Kock.

![](https://user-images.githubusercontent.com/2058763/33356242-4e8dcb02-d470-11e7-9593-ff3583fd5287.png)

Create another link in the chain and set it to be the Lock node, just like we did with the Key earlier. Once you've done that, go ahead and add the Finish as a child of the Lock node.

![](https://user-images.githubusercontent.com/2058763/33356256-61db6a5c-d470-11e7-9c32-0fd374b7b120.png)

Note that this time we checked the "Is Tightly Coupled" box, indicating that we should place the Finish node directly after completing the Lock node.

After that, define your Finish node and you're done with the Output! Note that since this is the last node, it doesn't have any children -- any children of the left-hand rule would get appended to it.

![](https://user-images.githubusercontent.com/2058763/33356392-12dc134c-d471-11e7-8f2a-b2de51241af8.png)

# Input Rules

The Input Rules use a simple state machine to define whether a given node in the mission chain matches the input or not. First, it eats the next node in the Mission Graph. If this next node matches one of our acceptable inputs, we'll try to eat the next node in the graph. If the next node matches one of our acceptable inputs, we'll eat the *next* node, and so on, and so forth.

As soon as we run into a node that does not match one of our acceptable inputs, we stop and return the result from the last node we ate. If we had some -- but not all -- of our acceptable inputs, we'll return failure. If we have none of our acceptable inputs, we also return failure. However, if we landed on a state which says it's okay to stop eating, then we return success.

To get started, we'll start by making a folder to store our input grammar.

![](https://user-images.githubusercontent.com/2058763/33356828-88e856e8-d473-11e7-8838-dfaa3b239641.png)

Now we need to make a new Data Asset, which will be a `Graph Input Grammar`.

![](https://user-images.githubusercontent.com/2058763/33356920-1c95fb0c-d474-11e7-9457-3a07f2f706f9.png)

I named mine "DefaultDungeon" -- you can name yours whatever you'd like (potentially prefacing with GIG_ or what have you).

![](https://user-images.githubusercontent.com/2058763/33356991-95e8f446-d474-11e7-8e95-56f9f24f0c1b.png)

We're going to make another one for our Accepted state. These need to be two separate states, since this is the state that will be "transitioned" into after we eat our default node. If, for whatever reason, our default node isn't in the starting graph, nothing will be eaten and the state machine will fail and nothing will be replaced. Otherwise, we eat our default node and transition into this state. This state doesn't have any acceptable inputs, so the state machine will end and we'll return success.

![](https://user-images.githubusercontent.com/2058763/33357038-ca71a622-d474-11e7-9298-75d12e26c20d.png)

Now we set up our Accepted state. We return Accepted, terminate immediately, and don't loop by default.

![](https://user-images.githubusercontent.com/2058763/33357217-c4a7c680-d475-11e7-8f16-67f97f703bdf.png)

Now to set up our DefaultDungeon state. We make a `DungeonMissionEdge`, which transitions to our AcceptedState and accepts our Start node as input. It also doesn't loop by default. We leave the Completion Type as Not Accepted.

![](https://user-images.githubusercontent.com/2058763/33357312-46b38fb0-d476-11e7-9b77-facdac270655.png)
![](https://user-images.githubusercontent.com/2058763/33357313-476ea3fe-d476-11e7-808e-f48ba839dae2.png)
![](https://user-images.githubusercontent.com/2058763/33357315-4905c648-d476-11e7-9908-076d0040fc8a.png)
![](https://user-images.githubusercontent.com/2058763/33357317-4a254dfa-d476-11e7-87be-5704ce48bb35.png)

If we wanted to, we could make the input chain longer, by changing the transition to a state which has a transition to another state which has a transition to another state (and so on). The generator will follow the input chain until one of the links doesn't match any conditions, and if the last link it processed said it's accepted, it will do the replacement. I've only ever tested links with 1 or 2 nodes, but in theory longer ones should work.

Almost there!

# Making the Replacement Rule

Let's make a new folder to hold our Replacement Rules. This is going to hold Data Assets determining the "rules" for replacing things in our dungeon.

![](https://user-images.githubusercontent.com/2058763/33360275-ecc25e20-d487-11e7-9d31-bad560f58e7c.png)

We'll use a `Dungeon Mission Grammar` this time, for our data asset. I'm calling mine MainReplacement, but, as always, you can call yours whatever you want.

![](https://user-images.githubusercontent.com/2058763/33360338-2710a2bc-d488-11e7-98cb-af780ce05b1b.png)
![](https://user-images.githubusercontent.com/2058763/33360455-92bc5d12-d488-11e7-968c-49384075fdb9.png)

Go ahead and open her up. We're asked for an input and an output. There should only be one option here for each of these, since we've only made one input and one output. Go ahead and set the Weight to 1.

![](https://user-images.githubusercontent.com/2058763/33360495-be59dbca-d488-11e7-8b4e-55854031f1ac.png)

Hooray! This is the hardest part of making the whole dungeon! You did it! Now, there's only one thing left to do when it comes to making the mission: [[Create the Dungeon Object]].

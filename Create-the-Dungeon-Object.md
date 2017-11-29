So, first things first -- let's create the Dungeon actor. Go ahead and search for "Dungeon". Drag and drop the Dungeon Actor into your level.

![](https://user-images.githubusercontent.com/2058763/33360558-0a0f4d8e-d489-11e7-9880-cc6886448a4a.png)
![](https://user-images.githubusercontent.com/2058763/33360584-2de9630c-d489-11e7-871c-c1572f378f47.png)

Now, make it into a Blueprint. I named mine "Dungeon_BP".

![](https://user-images.githubusercontent.com/2058763/33360612-4f901898-d489-11e7-98f1-e3d66de82d87.png)

Let's set up our actual mission (we're not touching the Space yet -- that comes later!). Click on the `Mission` on the left-hand side.

![](https://user-images.githubusercontent.com/2058763/33360687-9ffbb9b8-d489-11e7-84f1-936381aa396d.png)

Change the `Head` to be our "Start" node -- this is the node that will eventually be replaced by our entire dungeon. Set the Symbol ID to 1. Finally, add an element to the `Grammars` array. Set it to be that "MainReplacement" we made earlier -- it should be the only option in the list. This Grammars array will hold every single replacement we do on our graph, so if you ever decide to make some more Mission replacements (and you should!), make sure you add them here.

![](https://user-images.githubusercontent.com/2058763/33360726-d9737a3c-d489-11e7-9688-1d8a7391eb45.png)

Now, compile and ***SAVE EVERYTHING***. I mean ***EVERYTHING***. Ctrl+Shift+S saves all. Save again for good measure. I've fixed most of the crash bugs, but I can't make any guarantees, so it's ***SUPER IMPORTANT*** that you save. Then press Play.

Open your Output Log. If you don't have one, you can open the window by going here:
![](https://user-images.githubusercontent.com/2058763/33360803-43ba873c-d48a-11e7-936c-df3abcb345eb.png)

You should see something like this in the log:

```
LogMissionGen: Found 1 acceptable grammars for Starting Node.
LogMissionGen: Replacing Starting Node with Entrance->Key
Key->Lock
Lock=>Finish
.
LogMissionGen: Dungeon after replacement:
LogMissionGen: ->Entrance (1)
LogMissionGen:     ->Key (2)
LogMissionGen:         ->Lock (3)
LogMissionGen:             ->Finish (4)
LogMissionGen: Trying to create a dungeon starting from Entrance.
LogMissionGen: Trying to create a dungeon starting from Key.
LogMissionGen: Trying to create a dungeon starting from Lock.
LogMissionGen: Trying to create a dungeon starting from Finish.
LogMissionGen: Completed dungeon:
LogMissionGen: ->Entrance (1)
LogMissionGen:     ->Key (2)
LogMissionGen:         ->Lock (3)
LogMissionGen:             ->Finish (4)
```

Ta-da! You're done! We made a mission!

Now, for the next part: [[Creating the Space]].
As mentioned, a dungeon is split into two parts: a `Mission` and a `Space`. The space depends directly on the mission in order to determine which rooms to generate, so let's start with the Mission.

The Mission begins with an "alphabet", which is what defines the general category of rooms to generate. This can be specific (a "Mini Boss" room, which creates an arena to contain a mini-boss fight, spawns in a mini boss, and unlocks the exit door once the boss is defeated) to the general (an "endgame" symbol, which can represent a variety of different endgame paths, selecting one at random). Much like a child learning its ABCs, you have to "teach" the dungeon what "alphabet" it should use for dungeon generation.

You do this by defining different [Dungeon Mission Symbols](https://github.com/Jay2645/DungeonMaker/blob/master/Source/DungeonMaker/Public/Mission/DungeonMissionSymbol.h).

Once created, you tell the generator details about this symbol: Is it "terminal" (meaning it will spawn a specific room), or will it be replaced with another symbol? What rooms will it generate? Note that you probably don't have any rooms defined yet, so that question will be hard to answer -- don't worry, we'll get to that later.

Be sure to create one symbol to serve as the "Root." This symbol represents the whole dungeon, and is the first thing to get replaced. [The article this dungeon is based on](https://pdfs.semanticscholar.org/5716/8efaa56e7ee7742444a56c683e77738146cb.pdf) gives good examples of various symbols you can create (see the alphabet listed in Figure 4).

Next step: [[Making Replacement Rules]].
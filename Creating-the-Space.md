The Space is very different from the Mission. You have to define tiles, which are then replaced with different tiles, which then get placed into rooms. These rooms can then spawn "Ground Scatter", which are meshes or props placed on top of various tiles that give the room unique character. This can also be used to spawn quest-critical items inside of a room, place buttons/traps, etc.

The space is where I'm focusing most of my efforts at the moment, so it's very fluid and ever-changing. This guide was created on [commit #120f5ed](../tree/120f5ed66ae8dba1b32326addc7bcd434113d26e), but hopefully future commits preserve the spirit of what's going on. 

On the roadmap is a way to define different categories a room can be placed in -- if the generator thinks something should be a crypt, it should look and feel different than an atrium, etc. This is not implemented yet, but it's on the list.

We'll start by making a couple folders. The first folder will hold everything related to the dungeon space; the second one contains everything related to our dungeon tiles.

![](https://user-images.githubusercontent.com/2058763/33363130-eca9ea0a-d493-11e7-98bd-ea8c98bc00df.png)
![](https://user-images.githubusercontent.com/2058763/33363134-f18a7dc8-d493-11e7-9a1e-a752aecfc2e2.png)

As usual, we're going to go into our Miscellaneous->Data Assets, and this time we're going to spawn some `Dungeon Tile` objects. We want 4 of them -- "Default" (the default state of a tile -- not wall, not floor, just a tile of some kind), "Floor", "Wall", and "Entrance" (all self-explanatory).

![](https://user-images.githubusercontent.com/2058763/33363353-e165c64a-d494-11e7-9fe9-7a8f215a33f3.png)
![](https://user-images.githubusercontent.com/2058763/33363355-e1821b10-d494-11e7-9bad-104b33ce9169.png)

Set each one of them up like so:

![](https://user-images.githubusercontent.com/2058763/33363425-2feb28b4-d495-11e7-8f4f-730464167952.png)
![](https://user-images.githubusercontent.com/2058763/33363426-3013d58e-d495-11e7-805c-9451870dedba.png)
![](https://user-images.githubusercontent.com/2058763/33363427-303184c6-d495-11e7-978f-2225cc0caff5.png)
![](https://user-images.githubusercontent.com/2058763/33363428-3066142a-d495-11e7-82d7-8634efe248f9.png)

The "Floor" or "Wall" categorization is just a simple way of finding out if the player can ever pass through this tile or not. The Tile ID should be unique, so that it can be easily determined which tile is which -- the convention here is to use capital letters for non-final tiles (with no meshes assigned), and lowercase letters for final tiles.

Speaking of meshes, our three final tiles (the entrance, wall, and floor) should all have some meshes:

![](https://user-images.githubusercontent.com/2058763/33363521-8ddd96aa-d495-11e7-8bbd-1b71feabd2a9.png)
![](https://user-images.githubusercontent.com/2058763/33363522-8e0239d8-d495-11e7-8dbc-68ccf25bdda1.png)
![](https://user-images.githubusercontent.com/2058763/33363524-8e1fe15e-d495-11e7-92c6-c11547bf125b.png)

I'm using the default cube here for simplicity's sake -- if you have special floor, wall, and entrance tiles, you should use those. At the moment, tiles are hardcoded to be 500 Unreal units long in every direction -- this can be redefined in `UDungeonTile::TILE_SIZE`, if you need to change it. Eventually, this setting will be moved to the actual Dungeon Space actor.

Bear in mind that the `Ground Mesh` sets tiles on the ground, whereas the `Ceiling Mesh` can give your tiles a ceiling. For the purposes of this tutorial, we're ignoring the Ceiling Mesh since it'll cause issues with lighting. However, that doesn't mean you should! The easiest thing to do would be to make a Ground Scatter (see below) which attaches torches to any Wall tile -- this will ensure that the scene gets lit.

Now that we've set up our tiles, it's time to make our `Room Replacement Pattern`. As usual, we create a new folder for it, then we make a new Data Asset and set it to Room Replacement Pattern. I'm naming mine Default-Floor, indicating it takes "Default" tiles and replaces them with "Floor" tiles.

![](https://user-images.githubusercontent.com/2058763/33363702-59273d8e-d496-11e7-97db-dd93c0bf0b12.png)
![](https://user-images.githubusercontent.com/2058763/33363701-5904f724-d496-11e7-9e7b-6f07169e51cb.png)
![](https://user-images.githubusercontent.com/2058763/33363704-5944a8b0-d496-11e7-9abe-edadd7a4eaac.png)

Go ahead and set up the Room Replacement Pattern -- it should be self-explanatory:

![](https://user-images.githubusercontent.com/2058763/33363799-b61fd3c0-d496-11e7-80d5-0305dd606c96.png)
![](https://user-images.githubusercontent.com/2058763/33363800-b643906c-d496-11e7-83de-365e956c5a58.png)

Now, we open up our Dungeon Blueprint and update it with our default tiles.

![](https://user-images.githubusercontent.com/2058763/33363824-d75cfc70-d496-11e7-8838-8b4e9d6a6c4f.png)
![](https://user-images.githubusercontent.com/2058763/33363825-d77db30c-d496-11e7-8721-1fa30150c183.png)

Now, it's time to set up our first room! We're going to start with a "base" room, which all other rooms will derive from. We're going to create a new Blueprint, based off of a Dungeon Room class. As usual, this goes in a new folder, called "Rooms."

![](https://user-images.githubusercontent.com/2058763/33363990-62157f04-d497-11e7-9072-e41fac06bf5a.png)
![](https://user-images.githubusercontent.com/2058763/33363989-61f39c2c-d497-11e7-8034-dd0532d5fe1d.png)
![](https://user-images.githubusercontent.com/2058763/33363987-61cd97d4-d497-11e7-9732-413e0bdf04a1.png)
![](https://user-images.githubusercontent.com/2058763/33363985-61aab03e-d497-11e7-9b9e-a08cd4c0ee27.png)

We need to add our Room Replacement Pattern to our room:

![](https://user-images.githubusercontent.com/2058763/33364133-f2d422c0-d497-11e7-9ff1-124272a67dfb.png)

Now, we need to go back to the very beginning of this tutorial. Remember our Dungeon Mission Symbols? There was an option for room types at the very top, which we ignored at the time. Now we need to go back to it and add our newly-created room to those symbols.

![](https://user-images.githubusercontent.com/2058763/33364167-14231c56-d498-11e7-93c5-5d99b6355070.png)
![](https://user-images.githubusercontent.com/2058763/33364168-1443c0a0-d498-11e7-927b-ad4904719bd7.png)

I'm going to take this opprotunity to make a new level and place our Dungeon blueprint in there, so that we don't need to worry about the geometry of the rest of the level getting in our way.

![](https://user-images.githubusercontent.com/2058763/33364205-3f24989e-d498-11e7-9615-178c7cab9268.png)

Let's save everything one more time and give it a whirl!

![](https://user-images.githubusercontent.com/2058763/33364226-51663e7c-d498-11e7-8622-faddae7c7bee.png)

Look at that! You can see that it generated all of our rooms and connected them all up. It's a little big, so let's go adjust that in the Dungeon blueprint.

![](https://user-images.githubusercontent.com/2058763/33364271-7ae26f78-d498-11e7-9c6e-4fe3b87aad79.png)
![](https://user-images.githubusercontent.com/2058763/33364273-7afecc22-d498-11e7-9864-f688ca65f90d.png)

Now, if you try this again and again and again, you might notice that it generates the same room every time. By default, the Dungeon blueprint is set to generate from the same seed -- 1234. There's a checkbox you can check that lets you generate different dungeons, using a random seed. You can generate your own random seed if you wanted to be able to save a dungeon and then load it again later (so the player can save their progress in the middle of a dungeon without worrying about the dungeon being different next time they open the game).

![](https://user-images.githubusercontent.com/2058763/33364314-b8391782-d498-11e7-8d61-b0b4708bfbcc.png)

Now, it should generate different dungeons every time (ignore the extra Blueprints in the last screenshot; that's from a later part of this tutorial that we haven't quite gotten to yet).

![](https://user-images.githubusercontent.com/2058763/33364341-e65c7028-d498-11e7-80f8-f748eaff0c43.png)
![](https://user-images.githubusercontent.com/2058763/33364344-e6844a12-d498-11e7-9c26-4279c32a75dc.png)
![](https://user-images.githubusercontent.com/2058763/33364366-fda76a1c-d498-11e7-97d5-ea9b1a431e5b.png)

There's really only one thing left to do at this point: add functionality to our rooms! We'll cover that in our next section, [[Creating Ground Scatter]].
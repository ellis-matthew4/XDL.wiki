Add your Characters as AnimatedSprite nodes in Godot as children of the Characters node. The name should match the one you use in your script file. Alternatively, you could create a dictionary to map the references to the nodes, but this functionality is not built-in. The animations' names should match the emotes that you use in your script files.

Add your Positions as Position2D nodes as children of the Positions node. Again, the names should match.

Add your Backdrops as Sprite nodes as children of the Scenes node. Again, the names should match. You can also use AnimatedSprite nodes if you want animated backdrops.

As of version 1.3, none of the below is necessary.
1.3+ Instructions:

Add your Characters as AnimatedSprite nodes in Godot as children of the Characters node. The name should match the one you use in your script file. Alternatively, you could create a dictionary to map the references to the nodes, but this functionality is not built-in. The animations' names should match the emotes that you use in your script files.

Add your Positions as Position2D nodes as children of the Positions node. Again, the names should match.

Add your Backdrops as Sprite nodes as children of the Scenes node. Again, the names should match. You can also use AnimatedSprite nodes if you want animated backdrops.

As of version 1.3, none of the below is necessary.

All of the declarations in the constants file need to correspond to an actual node in your Godot instance, with the exception of Positions, which are created automagically. Positions are declared vectors with values from 0 to 1. In the future, it will be possible to declare pixel-perfect positions, but this is not currently possible.

```
Position left = (0.3,0.5) //Position [name] = Vector2(x,y)
```

If your game resolution is 1280x720 at the time of loading the constants file, it will compile to this:

```
Positions["left"] = { "x" : (1280 * 0.3), "y" : (720 * 0.5) }
```

Next is the Character Node. Each Character must have an AnimatedSprite Node in Godot that is a child of the "Characters" Node2D in Display.tscn. The constructor for these is as follows:

```
Character tom = "Tom"
```

This compiles to:

```
Characters["tom"] = { "path" : "Characters/Tom" }
```

The path is automagically converted to a child of the Characters node, while later referenced Animations are simply the name of an Animation in the AnimatedSprite object.



Next is the Backdrop object. All backdrops must be a Sprite node that is a child of the Scenes Node2D in Display.tscn:

```
Backdrop school = "School"
```

This compiles to:

```
Backdrops["school"] = "Scenes/School"
```

The path is automagically converted to a child of the Scenes node to make things easier.
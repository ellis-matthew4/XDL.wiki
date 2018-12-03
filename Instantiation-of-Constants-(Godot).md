All of the declarations in the constants file need to correspond to an actual node in your Godot instance, with the exception of Positions, which are created automagically. Positions are declared vectors with values from 0 to 1. In the future, it will be possible to declare pixel-perfect positions, but this is not currently possible.

```
Position left = (0.3,0.5) //Position [name] = Vector2(x,y)
```

If your game resolution is 1280x720 at the time of loading the constants file, it will compile to this:

```
Positions["left"] = { "x" : (1280 * 0.3), "y" : (720 * 0.5) }
```

Next is the Character Node, and it's Emotion Nodes. Each Character must have an AnimatedSprite Node in Godot that is a child of the "Characters" Node2D in Display.tscn. The constructor for these is as follows:

```
Character tom = "Tom"
Emotion happy
Emotion sad
```

This compiles to:

```
Characters["tom"] = { "happy" : 0, "path" : "Characters/Tom", "sad" : 1 }
```

The path is automagically converted to a child of the Characters node, and Emotions are compiled to an enumeration that represents the index of that particular frame in the AnimatedSprite object.



Next is the Backdrop object. All backdrops must be a Sprite node that is a child of the Scenes Node2D in Display.tscn:

```
Backdrop school = "School"
```

This compiles to:

```
Backdrops["school"] = "Scenes/School"
```

The path is automagically converted to a child of the Scenes node to make things easier.
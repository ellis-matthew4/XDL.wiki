SukiGD uses two main types of files: scripts and constants files.

Here is an example of a constants file:

```
POSITIONS: //This is called a header. It is a special keyword that declares the beginning of your position declarations.

Position left = (0.2,0.5) //This is the constructor for Positions. Do not put spaces within the parentheses! The floating point values represent your position on the screen, with (0.0,0.0) being the top-left corner, and (1.0,1.0) being the bottom-right corner.

CHARACTERS: //The Characters header declares the beginning of character declarations

Character paul = "Paul" //The constructor for a Character object gives it a reference value and a PATH to its controller Node in Godot. "Paul" could be replaced with "res://assets/scenes/Paul.tscn" or something if you do your own implementation

Emotion happy
Emotion sad //The Emotion keyword is basically an enum in dictionary form. Characters["paul"]["happy"] will return 0, and Characters["paul"]["sad"] will return 1.

BACKDROPS: //The Backdrops header declares the beginning of backdrop declarations

Backdrop school = "School" //The constructor for a Backdrop object. Again, reference and the name of its controller Node
```

And here is an example of a script file syntax:

```
scene [Backdrop] //Swaps the current backdrop with the specified one.

show [Character] [Emotion] at [Position] //Character, Emotion, and Position should all be constants declared in your constants file!

show [Character] [Emotion] [Position] //A 3-character less verbose version of the previous statement, for the lazy

hide [Character]

[Character] [Emotion] "String of dialogue" //This updates the Character's image and displays the dialogue

[Character] "String of dialogue" //This dislpays the dialogue without updating the Character's image
```
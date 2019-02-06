Here is a breakdown of the script syntax:

```
scene [Backdrop] //Swaps the current backdrop with the specified one.

show [Character] [Animation] at [Position] //Character and Position should all be constants declared in your constants file!

show [Character] [Animation] [Position] //A 3-character less verbose version of the previous statement, for the lazy

hide [Character]

[Character] [Animation] "String of dialogue" //This updates the Character's image and displays the dialogue

[Character] "String of dialogue" //This displays the dialogue without updating the Character's image

action [action] [args] //See page for the action keyword

label [labelName]: //creates a label of the given labelName

return //ends the current label

menu: //initiates a menu

option [String]: //creates an option with the given String for a declared menu

end //used to signify the end of a menu block

window [show/hide] //shows or hides the window

centered [String] //displays the given string at the center of the screen

#asdfasdfadsf //Any line with a # in column 0 will be considered a comment
```
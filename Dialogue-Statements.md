There are two valid syntaxes for the dialogue statements:

```
[Character] [Emotion] "String of dialogue" //This updates the Character's image and displays the dialogue

[Character] "String of dialogue" //This dislpays the dialogue without updating the Character's image
```

They compile as follows:

```
dialogue[index] = { "action" : "dialogue", "char" : "[Character]", "emote" : "[Emotion]", "string" : "String of dialogue" }

dialogue[index] = { "action" : "dialogue", "char" : "[Character]", "string" : "String of dialogue" }
```

The statement updates the Character node to match the specified Emotion index, and then displays the dialogue and name in the dialogue box.
Menus in SukiGD are slightly different from RenPy. The main difference is the use of the "option" keyword. This is what a menu declaration looks like:

```
menu:
    option "Option 1":
        [Dialogue]
        return
    option "Option 2":
        [Dialogue]
        return
    end
```

Each option creates an Anonymous Label, which is pushed onto the stack. The "end" keyword signifies the end of the menu block.
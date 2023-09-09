```bash
Name - string
PosX - number
PosY - number
Width - number
Height - number
PALETTE -- number (Palette Index)
Text - string
ToolTip - string
DIRECT - string ("Up", "down", "left", "right" Anchoring your ToolTip)
isSmall - bool
Visible - bool
IsClickable - bool
Clicked - bool (Default to false) [Only for Buttons]

```
`FUNCTIONS`
You don't have to call these functions by their name, just function()

This is the first function
OnClick - Called once

This is the second function
CallBack - Updated consistently

These are the current Elements that you can use

The root is the frame of your menu
```bash
InteractiveMenu.Root(N, X, Y, W, H, PALETTE, VISIBLE, Table)
```

The button is a clickable object of your menu
```bash
InteractiveMenu.Button(N, X, Y, W, H, PALETTE, CLICKABLE, VISIBLE, TIP, DIRECT, SMALL, ONE_TIME_FUNCTION, CALLBACK)
```

The Label is a display text object of your menu
```bash
InteractiveMenu.Label(N, X, Y, W, H, TXT, SMALL, VISIBLE, CALLBACK)
```

Ensure that your buttons and labels are within the Root
This is how I do it (Feel free to do it another way)
Example:
```
	self[table] = {}

	local mymenu = InteractiveMenu.Root("Example", 0, 0, 100, 100, 13, true, {})

	mymenu.Child = {Insert your Elements here}

	self[table] = {mymenu}
```

You can also use this function to position anything on your screen

`InteractiveMenu.ScreenPos(self, X, Y)`

Refer to Box Properties to get information about your Element
https://wiki.datarealms.com/LuaDocs/Box

`InteractiveBox[Name]`
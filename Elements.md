```bash
Name - string
PosX - number
PosY - number
X1 - TextPosX - number
X2 - TextPosY - number
Y1 - BoxPosX - number
Y2 - BoxPosY - number
Width - number
Height - number
PALETTE -- number (Palette Index)
PALETTE2 -- Change Color on Hover [Only for Buttons]
Text - string
ToolTip - string
DIRECT - string ("Up", "down", "left", "right" Anchoring your ToolTip)
isSmall - bool
OnHover - bool
Visible - bool
IsClickable - bool
Clicked - bool (Default to false) [Only for Buttons]

```
`FUNCTIONS`
You don't have to call these functions by their name, just function()

OnClick - Called once

CallBack - Updated consistently

These are the current Elements that you can use

The root is the frame of your menu
```bash
InteractiveMenu.Root(N, X, Y, W, H, PALETTE, VISIBLE, Table)
```

A box that can be used for a design of your menu
```bash
InteractiveMenu.Box(N, X, Y, W, H, PALETTE, VISIBLE, CALLBACK)
```

The button is a clickable object of your menu
```bash
InteractiveMenu.Button(N, X, Y, W, H, PALETTE1, PALETTE2, CLICKABLE, VISIBLE, TIP, DIRECT, SMALL, HOVER, ONE_TIME_FUNCTION, CALLBACK)
```

The Label is a display text object of your menu
```bash
InteractiveMenu.Label(N, X1, Y1, X2, Y2, W, H, TXT, SMALL, VISIBLE, CALLBACK)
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

You can use this function to get the screen of the player
`InteractiveMenu.GetScreen(actor)`

Refer to Box Properties to get information about your Element
https://wiki.datarealms.com/LuaDocs/Box

`local mybox = InteractiveMenu.GetBoxName(Name)`

To get the properties of your Element (Not the box) you can use
`local label = InteractiveMenu.GetChildName(self, menu, "MyLabel")`
if label.Visible then
print("Hello I am Visible! :D")
end

If you decide to use table.insert be sure to call `InteractiveMenu.InitializeTable(self, menu)` to update your menu
Do not call it during a loop! (Unnecessary)
# NOTE
In order to parent things, you have to do it after you set the name of the element!

Elements cannot have the same name or one will overwrite the other!

There is no perfect Derived data (Only the position)
# CollectionBox

## Description
The CollectionBox is a simple box. 98% of the time you will parent your elements to this.

Default size of a CollectionBox is 80 x 50

### Usage
1. Making a CollectionBox

```
self.CollectionBox = igui.CollectionBox()
self.CollectionBox:SetTitle("Title")
self.CollectionBox:SetName("Main")
self.CollectionBox:SetPos(Vector(10, 25))
self.CollectionBox:SetSize(Vector(150, 100))
self.CollectionBox:SetColor(146)
self.CollectionBox:SetOutlineColor(71)
self.CollectionBox:SetOutlineThickness(2)
```
This is how the CollectioBox looks

![Cortex_Command_bJtpKUJwLb](https://github.com/Bebomonky/InteractiveMenu/assets/64169768/05c3372c-7487-463e-a49b-ce1d3b790442)
- In a update function you can do this below

```
function Update()
	if self.Menu:Update(actor) then
		self.CollectionBox:Update(actor)
		self.Menu:DrawCursor(screen)
	end
end
```
You have to find a way to get your actor
- Global Script

```
local actor = self.GameActivity:GetControlledActor(Activity.PLAYER_1)

if actor.ClassName == "Actor" then
	actor = ToActor(actor)

	if self.Menu:Update(actor) then
		self.CollectionBox:Update(actor)
		self.Menu:DrawCursor(screen)
	end
end
```
- Actor
```
if self.Menu:Update(self) then
	self.CollectionBox:Update(self)
	self.Menu:DrawCursor(screen)
end
```

- Device
```
local actor = self:GetRootParent()
if actor and IsActor(actor) then
	actor = ToActor(actor)

	if self.Menu:Update(actor) then
		self.CollectionBox:Update(actor)
		self.Menu:DrawCursor(screen)
	end
end
```
# Button

## Description
A standard point and click button

Default size of a Button is 80 x 50

Think is update function that has the entity (the controlled actor in question). Aswell the screen towards the player that is controlling the actor

### Example Usage

```
local button = igui.Button()
button:SetName("MyFirstButton")
button:SetParent(self.CollectionBox)
button:SetPos(Vector(10, 15))
button:SetSize(Vector(26, 26))
button:SetColor(146)
button:SetOutlineThickness(2)

button.Think = function(entity, screen)
	button:SetOutlineColor(button.IsHovered and 117 or 144)
end
```
![Cortex_Command_WXGXh9gTgI](https://github.com/Bebomonky/InteractiveMenu/assets/64169768/e3136d86-0193-46da-90dd-78eae86b23ba)

# Label

## Description
A standard text label

There is no size to a label (Subject to change)
The position of a vector is Vector(0, 0)
When parented it goes to the left of the menu (like any other element aswell)

### Example Usage

```
local label = igui.Label()
label:SetName("MyFirstLabel")
label:SetText("Button01")
label:SetParent(self.CollectionBox)
label:SetPos(Vector(9, 45))
label:SetSmallText(true)
```
![Cortex_Command_CvCgHluN2M](https://github.com/Bebomonky/InteractiveMenu/assets/64169768/3b5ae161-1e0f-4d55-9d2a-7c57c711ccd4)

# ProgressBar

## Description
A standard progressbar that can be adjusted in size (and will always reach the end)

The progress bar works with fractions between 0 and 1 where 0 is 0% and 1 is 100%.

Everytime you reopen the menu, the progress will reset


(unless you have a ForceOpen and OneInstance set to true)

### Example Usage

```
local button = igui.Button()
button:SetName("MyFirstButton")
button:SetParent(self.CollectionBox)
button:SetPos(Vector(10, 15))
button:SetSize(Vector(26, 26))
button:SetColor(146)
button:SetOutlineThickness(2)

button.Think = function(entity, screen)
	button:SetOutlineColor(button.IsHovered and 117 or 144)
end

local progressTimer = Timer()
local progressDelay = 1000
local progressIsRunning = false

button.LeftClick = function(entity)
	if progressIsRunning then return end
	progressIsRunning = true
end

local pbar = igui.ProgressBar()
pbar:SetName("MyFirstProgressBar")
pbar:SetParent(self.CollectionBox)
pbar:SetPos(Vector(13, 70))
pbar:SetSize(Vector(100, 10))
pbar:SetBGColor(146)
pbar:SetFGColor(117)
pbar:SetOutlineColor(144)
pbar:SetDrawAfterParent(true)

pbar.OnComplete = function(entity)
	pbar:SetText("Completed!")
	progressIsRunning = false
end

pbar.OnProgress = function(entity, screen)
	if progressIsRunning then
		if progressTimer:IsPastSimMS(progressDelay) then
			pbar:SetFraction(pbar:GetFraction() + 0.05)
			progressTimer:Reset()
		end
		pbar:SetText(string.format("%.0f%%", pbar:GetFraction() * 100))
	end
end
```
![Cortex_Command_C03iS8SWI3](https://github.com/Bebomonky/InteractiveMenu/assets/64169768/e12cceb6-74d3-472a-9c1a-697610dc623e)
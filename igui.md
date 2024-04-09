# CollectionBox

- CollectionBox is drawn using DrawBoxFillPrimitive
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
This is how the CollectioBox looks

![Cortex_Command_bJtpKUJwLb](https://github.com/Bebomonky/InteractiveMenu/assets/64169768/05c3372c-7487-463e-a49b-ce1d3b790442)
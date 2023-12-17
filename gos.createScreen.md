Used to create the main gOS screen.

# Realm
Clientside

# Example
```lua
net.Receive( "gos_open", function()
	if not gos.screen or not gos.screen:IsValid() then
		gos:createScreen()
	end
end )
```
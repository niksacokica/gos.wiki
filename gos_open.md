Used to open the gOS on a client from the server. Mostly used from entities.

# Parameters
None

# Example
```lua
function ENT:Use( activator )
	if activator:IsPlayer() then
		net.Start( "gos_open" )
		net.Send( activator )
	end
end
```
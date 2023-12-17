Used to open the gOS on a client from the server. Mostly used from entities.

# Realms
It is sent from the server to the client.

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
Used to send the new status of the Developer mode after it has been changed.

# Realms
It is sent from the client to the server.

# Parameters
1. `Bool` devMode<br>
   <sup>The new value of the developer mode.</sup>

# Example
```lua
net.Start( "gos_set_dev" )
     net.WriteBool( not gos.devMode )
net.SendToServer()
```
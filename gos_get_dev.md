Used to send the status of the developer mode to the clients when it is either changed or when the client first connects.

# Realms
It is sent from the server to the client.

# Parameters
1. `Bool` devMode<br>
   <sup>The current developer mode status.</sup>
2. `Bool` first<br>
   <sup>Triggers loading all the files and folders inside `lua/gos/`.</sup>

# Example
```lua
net.Start( "gos_get_dev" )
    net.WriteBool( gos.devMode )
    net.WriteBool( first )
net.Send( ply )
```
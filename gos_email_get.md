Used to request either the details of the specific email or to get all outgoing and incoming emails in a basic [structure.](https://github.com/niksacokica/gos/wiki/gos_email_new#parameters)

# Realms
It is sent from the client to the server.

# Parameters
1. `Bool` all<br>
   <sup>Requests all the emails in the basic [structure.](https://github.com/niksacokica/gos/wiki/gos_email_new#parameters)</sup>
2. `String` id<br>
   <sup>ID of an email for which you want more details.</sup>

# Example
```lua
email.DoClick = function( self )
     net.Start( "gos_email_get" )
          net.WriteBool( false )
          net.WriteString( v["id"] )
     net.SendToServer()
end
```
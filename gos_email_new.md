Used to send the new email to recipient(s) and the sender.

# Realms
It is sent from the server to the client.

# Parameters
1. `String` type<br>
   <sup>Either "in" or "out". Denotes the type of the email.</sup>
2. `Table` info<br>
   <sup>Basic information about the email that was sent.</sup>
   <br><br><sup>It has the following structure:</sup>
   <br><sup>["title"] => Title of the email.</sup>
   <br><sup>["id"] => Id of the email.</sup>
   <br><sup>["send_rec"] => If the email type is "in", then it is the name of the sender. Otherwise, it is the name(s) of recipient(s)</sup>
   <br><sup>["time"] => The time when the email is sent.</sup>

# Example
```lua
net.Start( "gos_email_new" )
     net.WriteString( "in" )
     net.WriteTable( { ["title"] = title, ["id"] = id, ["send_rec"] = sender_name, ["time"] = sendTime } )
net.Send( rec )
```
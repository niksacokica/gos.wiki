Used to send the status of the developer mode to the clients when it is either changed or when the client first connects.

# Realms
It is sent from the client to the server.

# Parameters
1. `String` recipients<br>
   <sup>The list of people that will receive the email. For usage check [here.](https://github.com/niksacokica/gos/wiki/Email#usage)</sup>
2. `String` title<br>
   <sup>The title of the email.</sup>
3. `String` body<br>
   <sup>The body of the email.</sup>

# Example
```lua
net.Start( "gos_email_send" )
     net.WriteString( newShowEmailPanels[2]:GetText() )
     net.WriteString( newShowEmailPanels[4]:GetText() )
     net.WriteString( newShowEmailPanels[5]:GetText() )
net.SendToServer()
```
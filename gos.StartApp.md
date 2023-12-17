Used to start a specific app.

# Realm
Clientside

# Arguments
`Table` app
   <br><sup>Table of an app to be started.</sup><br>
   <sup>It has the following [structure.](https://github.com/niksacokica/gos/wiki/gos.AddApp)</sup>

# Returns
`DFrame` window
   <br><sup>Apps main window.</sup>

# Example
```lua
gos:StartApp( gos.apps["text editor"] )
```
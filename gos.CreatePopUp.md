Used to create a pop-up and register it.

# Realm
Clientside

# Arguments
`Panel` parent
   <br><sup>The parent for the pop-up.</sup>

`String` name (default = "Generic PopUp")
   <br><sup>The name under which the pop-up will be registered.</sup>

`String` icon (default = "gos/app_icons/default_popup.png")
   <br><sup>The path, relative to materials, for the pop-up icon.</sup>

# Returns
`DFrame` window
   <br><sup>Main pop-up window.</sup>

# Example
```lua
gos:CreatePopUp( window, "File explorer warning" )
```
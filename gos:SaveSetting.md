Used to save the value of a specific setting.

# Realm
Clientside

# Arguments
`name` setting
   <br><sup>Short ID of the setting.</sup>

`Any` newValue
   <br><sup>The new value for the setting.</sup>

# Example
```lua
function toggle:OnChange( val )
     gos:SaveSetting( "cc_dark_mode", val )
end
```
Used to get the value of a specific setting.

# Realm
Clientside

# Arguments
`name` setting
   <br><sup>Short ID of the setting.</sup>

`Any` defaultReturn
   <br><sup>The return in case the setting doesn't exist.</sup>

# Returns
`Any` value
   <br><sup>The value of the setting in question. Or if it doesn't exist, the value of defaultReturn.</sup>

# Example
```lua
toggle:SetValue( gos:GetSetting( "cc_dark_mode", false ) )
```
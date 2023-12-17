Used to register a new command.

# Realm
Clientside

# Arguments
`table` cmd
   <br><sup>The table denoting a command to be added.</sup><br>
   <br><sup>It has the following structure:</sup>
   <br><sup>["cmd"] => Your commands name. It is case-insensitive. And since there cannot be 2 commands with the same name, DATE == date.</sup>
   <br><sup>["creator"] => Name(s) of creator(s).</sup>
   <br><sup>["description"] => Short description for your command.</sup>
   <br><sup>["help"] => This is printed using the help command.</sup>
   <br><sup>["function"] => The main logic for your command.</sup>

# Example
```lua
gos:AddCommand({
	["cmd"] = "ver",
	["creator"] = "niksacokica",
	["description"] = "Displays the gOS version.",
	["help"] = "VER",
	["function"] = function( args, window )
		return "\n17.12.2023.\n"
	end
})
```
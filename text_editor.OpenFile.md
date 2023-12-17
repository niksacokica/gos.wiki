Used to open a specific file in the text editor.

# Realm
Clientside

# Arguments
`string` filePath
   <br><sup>Path to the file which will be open.</sup>

# Example
```lua
window.OpenFile = function( self, filePath )
     self.fileName = string.GetFileFromFilename( filePath )
			
     editor:SetText( file.Read( filePath, "DATA" ) )
end
```
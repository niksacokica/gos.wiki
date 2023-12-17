Used to open a specific file in the text editor.

# Arguments
`string` filePath
   <sup>Path to the file which will be open.</sup>

# Realm
Clientside

# Example
```lua
window.OpenFile = function( self, filePath )
     self.fileName = string.GetFileFromFilename( filePath )
			
     editor:SetText( file.Read( filePath, "DATA" ) )
end
```
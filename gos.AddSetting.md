Used to register a new setting.

# Realm
Clientside

# Arguments
`table` setting
   <br><sup>The table denoting a setting to be added.</sup><br>
   <br><sup>It has the following structure:</sup>
   <br><sup>["setting"] => Short ID for the setting. It is case-insensitive. And since there cannot be 2 settings with the same name, NEW_SETTING == new_setting.</sup>
   <br><sup>["creator"] => Name(s) of creator(s).</sup>
   <br><sup>["title"] => Title of your setting. This is the big text in the Settings app.</sup>
   <br><sup>["description"] => Short description for your setting. This is the small text in the Settings app.</sup>
   <br><sup>["category"] => The main category for your setting. In the Settings app, it's the ones on the left of the screen.</sup>
   <br><sup>["subCategory"] => A sub-category for your setting in the list of settings.</sup>
   <br><sup>["visible"] => Logic for who should be able to access this setting and who is not.</sup>
   <br><sup>["function"] => The main logic for your setting.</sup>

# Example
```lua
gos:AddSetting({
	["setting"] = "cc_dark_mode",
	["creator"] = "niksacokica",
	["title"] = "Calculator Dark Mode",
	["description"] = "Enable/disable calculator dark mode.",
	["category"] = "Calculator",
	["subCategory"] = "Appearance",
	["visible"] = function()
		return true
	end,
	["function"] = function()
		local toggle = vgui.Create( "DCheckBox" )
		toggle:SetPos( 0, 0 )
		toggle:SetSize( ScrW() * 0.05, ScrH() * 0.04 )
		toggle:SetValue( gos:GetSetting( "cc_dark_mode", false ) )
		
		local togPos = toggle:GetChecked() and 0.0285 or 0.0115
		local clicked = false
		
		local function drawCircle( x, y, radius, seg )
			local cir = {}

			table.insert( cir, { x = x, y = y, u = 0.5, v = 0.5 } )
			for i = 0, seg do
				local a = math.rad( ( i / seg ) * -360 )
				table.insert( cir, { x = x + math.sin( a ) * radius, y = y + math.cos( a ) * radius, u = math.sin( a ) / 2 + 0.5, v = math.cos( a ) / 2 + 0.5 } )
			end

			local a = math.rad( 0 )
			table.insert( cir, { x = x + math.sin( a ) * radius, y = y + math.cos( a ) * radius, u = math.sin( a ) / 2 + 0.5, v = math.cos( a ) / 2 + 0.5 } )

			surface.DrawPoly( cir )
		end
		
		local color_red = Color( 255, 0, 0 )
		local color_green = Color( 0, 255, 0 )
		toggle.Paint = function( self, w, h )
			draw.RoundedBox( 50, 0, 0, ScrW() * 0.04, ScrH() * 0.04, color_black )
			draw.RoundedBox( 50, ScrW() * 0.002, ScrH() * 0.003, ScrW() * 0.036, ScrH() * 0.034, toggle:GetChecked() and color_green or color_red )
			
			draw.NoTexture()
			surface.SetDrawColor( color_white:Unpack() )
			drawCircle( ScrW() * togPos, ScrH() * 0.02, ScrH() * 0.0178, 50 )
			
			if not clicked then return end
			if toggle:GetChecked() then
				togPos = Lerp( 0.1, togPos, 0.0285 )
				
				if togPos == 0.0285 then clicked = false end
			else
				togPos = Lerp( 0.1, togPos, 0.011 )
				
				if togPos == 0.011 then clicked = false end
			end
		end
		
		function toggle:OnChange( val )		
			clicked = true
			
			gos:SaveSetting( "cc_dark_mode", val )
		end
	
		return 0.07, 0.15, toggle
	end
})
```
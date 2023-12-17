This is a step-by-step guide on how to create your own app for gOS. In this example, we will create an Internet Explorer.

# Preparation
Before we can create an app, we need to get an icon for it.
<br><br><br>
Here is our Internet Explorer icon.<br>
<img src='https://github.com/niksacokica/gos/assets/65570607/8d6548bb-6f4e-4528-9588-041711ae7582)' width='200'>

# Creation
Before we can do any actual code, we need to create our app file. It should be in "lua/gos/apps".<br>
You don't have to worry about including it anywhere, that is done automatically.

<br>

![](https://github.com/niksacokica/gos/assets/65570607/fbc2b753-6fe0-486f-be4f-5ce519488be5)

# Start
Now we are ready to start coding. Before launching Garry's Mod, we should add at least a basic structure to our app, so it is loaded.

The basic structure for our file looks like this (we will explain what it all means in a bit):<br>

![](https://github.com/niksacokica/gos/assets/65570607/bb757f4a-d4de-4955-b372-4159ae5bfea3)

### App structure

```lua
gos:AddApp({
	["name"] = "Internet",
	["icon"] = "gos/app_icons/internet.png",
	["creator"] = "niksacokica",
	["window"] = function( window )
		
	end
})
```

<br>["name"] => The name of your app. This field is case-insensitive. And since there cannot be 2 apps with the same name, this means that INTERNET == internet.
<br>["icon"] => The path to your icon, relative to the materials folder.
<br>["creator"] => Name(s) of creator(s).
<br>["window"] => A place where we will write our apps logic. Has to be a function that gets the window parameter. More about it [here]()

# Coding
Now we are ready to start creating the logic of our app. But before we do any coding, make sure you turn on the developer mode in the settings. This will allow you to make edits to your app without any errors.

![](https://github.com/niksacokica/gos/assets/65570607/44e298fb-3478-4f05-b391-f64db6cd2c31)

<br><br><br>
Now, let's get to coding.<br>
First, we position our window, we resize it, set its title to nothing, and hide the close button. Do not worry, closing the gOS will also close the app.

![](https://github.com/niksacokica/gos/assets/65570607/c84f8e57-6815-40f9-9a10-d96b51836817)

This is the result:

![](https://github.com/niksacokica/gos/assets/65570607/5bb8ce70-76f8-46cc-a779-92d32c1a0fcd)

<br><br><br>
It doesn't look that great, does it?<br>
So let's make it nicer by using the paint function.

![](https://github.com/niksacokica/gos/assets/65570607/e12cfbbc-c74b-4d2a-b4f5-ce3b31cd5a64)

This is the result:

![](https://github.com/niksacokica/gos/assets/65570607/0c56302b-e796-4efe-ba7e-ef74f7b1e51a)

<br><br><br>
Already looks better, but it's missing something. A close button. We can't always be exiting the whole OS when we want to close the app. Well, while testing we will, but later on we won't.
<br>So let's add a close button. I have modeled mine after the Windows close button.

![](https://github.com/niksacokica/gos/assets/65570607/2d194f08-71e9-4d5e-9c68-a3aca0987fe5)

And the result:

![](https://github.com/niksacokica/gos/assets/65570607/22d271f2-d6aa-4399-8a8f-ad8a866419de)

<br><br><br>
Now we add the click action to the button.

![](https://github.com/niksacokica/gos/assets/65570607/d2c70eb5-51f5-49ce-9c28-93deff5ab8f5)

<br><br><br>
Since we are making an Internet Explorer, we need a way to browse the internet. Thankfully there is a derma panel just for that.
<br>https://wiki.facepunch.com/gmod/DHTML
<br>Lets add it.

![](https://github.com/niksacokica/gos/assets/65570607/51733643-b172-4ea1-8778-74b528fc2340)

Here it is how it looks:

![](https://github.com/niksacokica/gos/assets/65570607/5a62dca0-0d4f-4084-a3a1-8fb8099512bc)

<br><br><br>
We are nearly done. We just need to add controls to our window. You know, to go back, home and a browse bar where we can search the internet.

![](https://github.com/niksacokica/gos/assets/65570607/d35bdf50-5fba-4ede-97ec-db9a3ef3bb3a)

# Result

![image](https://github.com/niksacokica/gos/assets/65570607/6946ada0-ef1b-4bfd-b01e-b7ceb159e5ae)

Now that's one great-looking browser. And you are now ready to create your own apps. The full code can be found [here.](https://github.com/niksacokica/gos/blob/main/lua/gos/apps/internet.lua)
The Post-Sotv workflow for ripping characters does not rip the character's textures alongside the model. This will need to be done separately.
With the character's bundle loaded, go to "Filter Type" at the top of the window and select Texture2D.

![image](https://user-images.githubusercontent.com/8129796/171808236-a4a70b03-2509-46a6-85f1-99c20a15e365.png)

Then you can select Export -> Filtered Assets. This will export just the textures into the folder you specify in the window that pops up.

![image](https://user-images.githubusercontent.com/8129796/171808253-15f8fe1b-834b-4634-b704-64191a856682.png)

For most characters you'll be looking for textures with Diffuse, Normal, and Emission in their names as those will likely be the textures that are applied to the meshes.
# Process of Creation

### Paper planning

![Scene 1](https://cdn.discordapp.com/attachments/838059145001041920/839560092357885962/20210505_185131.jpg)

![Scene 2](https://cdn.discordapp.com/attachments/838059145001041920/839560152163287051/20210505_185142.jpg)

I started out by drawing a simple shape for each level. Due to my mechanic needing the creation of two "levels" per scene I would only need a basic shape that would suit both. Any extra details could be added during creation.

### 1st level creation

The first level would be a dilapidated city in the "unideal" world and a forest in the "ideal" world.

Firstly I laid out the ground that stays consistent between both levels.

I then created the forest, using trees and bridges from an asset pack. Finally, for the end of the forest, I created an entrance to the mine. I used the log prefab from an asset pack and reshaped it so that it could be used as a wooden support structure that you'd find in a mine or at the entrance. I placed some rocks around it too to make it look a bit more appealing.

To create the dilapidated city I firstly got a number of buildings from an asset pack and re-sized them to sit the scale of the scene. I then added bushes to the buildings to look like nature was taken over. Finally, I created a sewer pipe entrance and iron bars with pro-builder for the end of the level.

### 2nd level creation

The second level would be a sewer in the "unideal" world and a gemstone mine in the "ideal" world.

To create the second level I followed my plan that I'd made of the basic shape. I firstly built the mine section, making sure that I kept the sewer level that you would be swapping to while traversing around it.

When creating the sewer level I built it out in sections. Firstly I created sections of the sewer so that I could build it in pieces. Any other parts of it I would be able to edit separately later.

# The "Ideal Vision" Mechanic

After getting the mechanic initially working I then had to add a timer and I had to give a select amount of uses to ensure that the player couldn't just put a paperweight onto "V" and complete the entire level.

After which I realised that the player could get trapped within buildings and just stay in them. This took a lot of the immersion out of the game and I wasn't happy with that. Though it took a very long time, through the use of clever coding now whenever the player comes out of the ideal world the code will check to see if the player is in a collision with buildings and other objects tagged with the tag "objects". If they are the player will be sent back to the beginning of the level.
<em>Disclaimer: Everything on these pages is subject to change. The information on this page will likely change several times throughout the course of development. All discussion and suggestions can be found on the [Discord](https://discord.gg/kjwJwjK).</em>
# Overview
Assets will be imported into the game in order to load a range of features including the player, macrostructures, weapons, flora, spells, enemies and many more. Art assets will be primarily discussed on this page, with details involving music and sound effects coming at a later time.
# Magicavoxel
Magicavoxel is the primary program which will be used to create art assets for Veloren. The program is a lightweight 8-bit editor, featuring an interactive ray tracing renderer. The program is free to use and requires no commercial license. It provides the tools to not only easily produce models but also to rapidly edit models to create variants in a highly streamlined process. It's available for Windows, Mac and can be easily run via Wine on Linux.
# .vox format
For the time being, artists will produce art files in a .vox format for import into the game. This lightweight format saves the geometry and color for our game models, and critically will also store the "palette" that was used to create the model, consisting of a 256 color grid containing the RGB data for every color that is utilized in the model (and any remaining, unused colors).
Importantly, the location within the palette will be saved in the file and known by the game engine for each color within the model, which allows us to assign specific properties for those palette locations. Read below for further details about how this is advantageous.
# The Palette and You
The file format that we've chosen will tell our program from which position (1-256) a specific color on the model was chosen from.

**Big voxels**

By creating models with this in mind, we can feed the game a model which will have material properties consistent to its palette positions. For example, in the current palette, positions 193-208 are designated for leaf-like structure, while positions 209-224 correlate to wood-like material. By creating a tree with several browns from the wood-like range, and several greens from the leaf-like range, the game will understand exactly what these two materials are, and will treat them appropriately. Wood and leaves will be allowed to burn while stepping on leaves will sound appropriate, and perhaps upon breaking a portion of the tree's trunk, the game will know to drop wood as a resource.
We have one static palette for the big chunk related voxels, the palette in .vox file will be ignored. It is currently available for download for voxel artists in our [discord server](https://discord.gg/kjwJwjK).

**Small voxels**

Any models that are gonna use the small voxels will have their palette loaded from the .vox file, so you can use any custom palette you want with them.
# Materials
Most materials are not complex and have been described previously. Currently, materials set aside which will require unique properties are wood-like, leaf-like, sand-like, metal-like, fabric-like and stone-like. Additionally, slots in the palette are reserved for a few more unique materials. Fire and water both hold positions within the palette, allowing use to place these with color variation and assign them properties. Additionally, a slot is reserved for a helium-like gas material, to be implemented at a later date.

Finally, two critical materials also contained in the palette are foundation and inside air, both created in order to allow structure creation to mesh seamlessly with terrain generation. Placement of a house on uneven land can result in the land "cutting through" a house, and since nobody wants a mountain in their living room, the inside air block is used to fill the interior of houses as well as window positions and doorways. This material will be removed from the model upon placement in game allowing for an empty house that isn't intruded on by any uninvited tree guests.

Last, four positions are dedicated to "foundation" material, which will be placed along the bottom area of the model extending downward. This foundation material allows for adaptation to the land as well, allowing for the structure to have a guaranteed surface which it can entirely plant in the ground, even if the foundation is taller at some points than others. The foundation will cover the entire bottom surface of the structure in length and width, and in order to determine how tall to make your foundation, find the longest dimension of the structure, take its size and divide it by 2 to find foundation height. A 30 long by 26 wide house will have a foundation height of 30/2=15.

# Scaling
Different types of assets will be different sizes, and more importantly will hold different levels of detail. Currently we work with two scales, though as we continue development and get into visual tests, we will likely need to expand into additional scales. For now, however, the two scales used are landscape voxels and mini voxels, which are large and small, respectively. Landscape voxels are what we've discussed so far, they form the terrain, trees, rocks, buildings and others, while mini voxel formations include the player itself, weapons, non-contact assets such as flora, enemies, NPCs and others. Models created in the large and small scales are identical in every way except for their config files, which are used to tell the engine how to interpret the scale of the file.

# Weapons and Armor
Weapons and armor will be created in line with what the classes and combat for the game will require. Sizing constraints are important here in order to ensure uniformity across models, maintain consistency of hitboxes and allow for proper animation.

Some equipment has unique rules which are important to be familiar with:

Weapons: [X= 12 and below] [Y= 12 and below] [Z= 32 and below] <em>The maxes are for a large weapon, stay below these constraints</em>

Chestpieces: [X= 10] [Y= 7] [Z= 11] Your model should be these sizes for chestpieces, though you can edit and remove individual voxels, the model shouldn't get smaller or bigger, it should extend out to these boundaries.

Shoulders, gloves, boots: Use the .vox templates. For these type of models, we are using set 3d models for simplicity, uniformity and ease of creation. You will be able to find variants in shapes of these models, and may edit the colors of these models to make them unique.

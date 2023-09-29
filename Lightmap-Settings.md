Lightmaps are pre-rendered lighting and shadow data used in _Marble It Up! Ultra_ levels. This page will go over how to generate and export lightmaps for your level.

![comparison](https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/4633541/352275aa-3bf9-48a0-9fb9-691c91d7c2a1)

# Generating Lightmaps

Lightmaps are baked using the Lighting Window, which can be found at `Window -> Rendering -> Lighting`.

This window contains many settings for adjusting how the lighting in your level will look. To quickly apply good settings, go to the menu bar and click `Marble It Up -> Fix Lightmap Settings`.

![quick](https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/4633541/15c1b010-1b9b-441b-bd95-9604f58d3317)

To render lightmaps, click the `Generate Lighting` button in the bottom-right corner. This process can take anywhere from a few seconds to several minutes depending on the complexity of level geometry and the power of your hardware.

The direction of cast shadows depends on the angle of the `Sun` object. You can experiment with different Sun rotations to give your level a different appearance!

# Exporting Lightmaps

If you try to export your level immediately after generating lightmaps, it will fail. This is because lightmap textures need to be compressed to a more efficient texture format.

Lightmap textures are saved in a folder alongside the scene file. There are two textures that get packed into the level file: a light texture, and a shadowmask texture.

Select `Lightmap-0_comp_light` and besides the `General` tab and select the computer icon tab. Check the box for `Override for PC...` and change the `Format` to `RGBA Crunched DXT5`.

Repeat the above for `Lightmap-0_comp_shadowmask` and change its `Format` to `RGB Crunched DXT1`.

![formats](https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/4633541/2d5467b1-48c2-4a23-b83c-8261dfb4c9d8)

With these settings, your level should export with fancy lighting!

# Common Problems

> Why do some objects have no lighting after generating lightmaps?

Lighting will only be baked on objects marked as `Static` in the inspector. Dynamic objects (such as powerups and elevators) should not be marked as Static since they move.

![static](https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/4633541/4ab1cee9-f214-4284-9b4a-5db6007100dc)

> Why is my level covered in garbage lighting data?

It is possible that some meshes do not have Lightmap UVs. To fix this, click the `Lightmap UVs` button in the ProBuilder window and regenerate the lighting.

![uv2](https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/4633541/8631472f-5d1f-4be1-ad47-69687cff3b4b)

> Why do I have multiple lightmap textures?

For very large levels, generating lightmaps may result in multiple textures such as `Lightmap-1`, `Lightmap-2`, `Lightmap-3`, etc. This means the first lightmap texture ran out of space, which is undesirable since the game will only use `Lightmap-0` textures.

To fix this, either increase `Max Lightmap Size` to a larger value or decrease `Lightmap Resolution` to a lower value.
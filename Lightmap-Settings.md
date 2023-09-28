Lightmaps are pre-rendered lighting and shadow data used in _Marble It Up! Ultra_ levels. This page will go over how to generate and export lightmaps for your level.

![comparison](https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/4633541/f0694c73-e58f-4899-87f6-54a5d8bcd105)

# Generating Lightmaps

Lightmaps are baked using the Lighting Window, which can be found at `Window -> Rendering -> Lighting`.

This window contains many settings for adjusting how the lighting in your level will look. To quickly apply good settings, go to the menu bar and click `Marble It Up -> Fix Lightmap Settings`.

![quick](https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/4633541/6282c140-e282-4f74-9828-1e11201e6b14)

To render lightmaps, click the `Generate Lighting` button in the bottom-right corner. This process can take anywhere from a few seconds to several minutes depending on the complexity of level geometry and the power of your hardware.

The direction of cast shadows depends on the angle of the `Sun` object. You can experiment with different Sun rotations to give your level a different appearance!

# Exporting Lightmaps

If you try to export your level immediately after generating lightmaps, it will fail. This is because lightmap textures need to be compressed to a more efficient texture format.

Lightmap textures are saved in a folder alongside the scene file. There are two textures that get packed into the level file: a light texture, and a shadowmask texture.

Select `Lightmap-0_comp_light` and change its `Format` to `RGBA Crunched DXT5`.

Select `Lightmap-0_comp_shadowmask` and change its `Format` to `RGB Crunched DXT1`.

![formats](https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/4633541/b1ca8b88-c8df-4abe-a8d6-17b530b4f16b)

With these settings, your level should export with fancy lighting!

# Common Problems

> Why do some objects have no lighting after generating lightmaps?

Lighting will only be baked on objects marked as `Static` in the inspector. Dynamic objects (such as powerups and elevators) should not be marked as Static since they move.

![static](https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/4633541/4733048f-a9bc-48d2-8691-65d280b64b17)

> Why is my level covered in garbage lighting data?

It is possible that some meshes do not have Lightmap UVs. To fix this, click the `Lightmap UVs` button in the ProBuilder window and regenerate the lighting.

![uv2](https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/4633541/05c547b4-875b-4898-929b-2fd982a67520)

> Why do I have multiple lightmap textures?

For very large levels, generating lightmaps may result in multiple textures such as `Lightmap-1`, `Lightmap-2`, `Lightmap-3`, etc. This means the first lightmap texture ran out of space, which is undesirable since the game will only use `Lightmap-0` textures.

To fix this, either increase `Max Lightmap Size` to a larger value or decrease `Lightmap Resolution` to a lower value.

> How do I bake lightmaps on movers?

It is possible to generate lightmaps on movers, which can be desirable if the mover is particularly large and casts shadows on itself. 
This is done by marking the mover as `Static` then proceeding to generate lightmaps. When the lightmaps are baked, unmark the movers as `Static`.

Note that the lightmaps are still baked and there is no dynamic lighting. It is recommended to move the movers away from other geometry when baking the lightmaps, so that a moving object does not cast shadows unnaturally on a static component, or vice-a-versa.
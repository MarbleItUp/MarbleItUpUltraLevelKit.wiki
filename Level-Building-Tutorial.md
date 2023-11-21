***
Included with the Marble It Up! Ultra Level Kit are several tutorial scenes intended to introduce the user to the basics of MIU level editing. Follow this document to learn how to create and export MIU levels!

After importing the level kit package into your Unity project, the tutorial scenes can be found in the project in `Assets/Scenes/Tutorial Levels`. Open the scene "Object Placement" to get started.

In Unity, you can look around the 3D view by holding right click and moving the mouse. You can navigate around the 3D view by holding right click and using WASD to move horizontally and QE to move vertically. Hold Shift to move faster.

Before continuing, ensure that the MIU Level Kit window is opened by clicking `Marble It Up > Open Level Kit Window` in the Unity toolbar. Also ensure that the ProBuilder window is opened by clicking `Tools > ProBuilder > ProBuilder Window` in the Unity toolbar. If either of these are missing, your project has not been set up correctly!

<p align="center"> <img width="730" height="254" src="https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/64559457/c4eb74a7-4498-41eb-a9ba-debe66f9753d"> </p>

## Object Placement
<p align="center"> <img width="1087" height="606" src="https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/64559457/e68deff7-a5a2-47c2-83bc-c09f912c5c80"> </p>

This scene features some level geometry, but with no way to complete or even play it.
In order to export a level from the level kit, it must have a Start Pad, an End Pad, a Level Bounds, and a Medal Times. All of these can be accessed from the MIU Level Kit tab. Click on an item to spawn it into the scene.

<p align="center"> <img width="390" height="587" src="https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/64559457/5757d099-5607-42eb-95b0-f1cc1c62e75d"> </p>

Once you have spawned the item, it will appear in the 3D viewport and in the scene hierarchy. Click on it in either place to select it. Once it is selected, you can drag it around the scene using the red, green, and blue movement axes.

<p align="center"> <img width="427" height="240" src="https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/64559457/46a9dacb-744a-4b16-a8fc-7a9dbc11229c"> </p>

If you do not see the movement axes, ensure that the Move Tool (press W) is currently active, and ensure that your ProBuilder mode is set to Object Selection.

<p align="center"> <img width="549" height="149" src="https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/64559457/5862e70a-025e-4bb0-b5fa-1e72b10e8076"> </p>

Try adding a Start Pad and End Pad into the scene, and place them like so:

<p align="center"> <img width="468" height="217" src="https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/64559457/e847ba2f-abc5-4c70-8798-9e7d9eace1a7"> </p>

You will have to rotate the Start Pad to make it face the right way. Select it, then activate the Rotate Tool (press E) and use the green wheel to spin it around. Hold Control to snap to the nearest 15° angle.

<p align="center"> <img width="427" height="240" src="https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/64559457/0745252e-73da-4cfa-bf52-5c6cefd7cb61"> </p>

Next, add a Level Bounds. It will automatically try to fit your level geometry, but you can adjust its position and scale by moving it and adjusting the Size field in its BoxCollider component.

<p align="center"> <img width="610" height="256" src="https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/64559457/e01e4975-4279-49d0-8934-b45d502c261a"> </p>

Finally, add a Medal Times. This is where you set your level's Silver, Gold, and Diamond times, as well as where you write your Author name and apply physics modifiers.

<p align="center"> <img width="492" height="609" src="https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/64559457/c6f640fb-7bac-4a13-a2a3-97e826f63949"> </p>

With all of these objects added, you should now be able to export your level. In the MIU Level Kit window, choose a location to save the level to, and then hit the Export button!

<p align="center"> <img width="390" height="189" src="https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/64559457/004d8f56-b077-4b4f-b4eb-885dedf90ff6"> </p>

The level can be loaded in the Level Tester. Launch it through Steam by hitting Play, then checking `Play Level Tester` instead of `Play Marble It Up! Ultra`. You can then find your exported level file and load it via `Load File`.

<p align="center"> <img width="854" height="480" src="https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/64559457/0b040ec9-5b0e-4778-ab54-6bfcef3345ab"> </p>

Through testing the level, you might notice that we still can't finish it - powerups are needed here! Add some to allow the marble to jump up the wall and across the gap, then hit the Export button again. As long as it is still loaded in the tester, it will detect the re-export and update live in-game.

With these powerups added alongside the core level objects, we finally have an exported and completable level!

## Movers
<p align="center"> <img width="1087" height="606" src="https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/64559457/e8b99173-0d73-42ee-a361-b878132606b5"> </p>

This scene features some moving platforms, but they are not correctly set up yet. Let's do that!

In order to make some geometry a mover, we need to select it, click on Add Component in the inspector, and add an ElevatorMover component. Let's add one to the platform named `Mover_Auto`.

<p align="center"> <img width="587" height="258" src="https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/64559457/f451e89d-3e72-4172-b8b9-37968a05c36f"> </p>

The ElevatorMover component allows us to define mover behavior on our platform. You can check what each field does by mousing over it.

<p align="center"> <img width="479" height="352" src="https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/64559457/6d37ec10-d8ca-47d2-ac9f-c2bf0e2a77ae"> </p>

For Mover_Auto, we need it to move 32 units in the Z direction. Set the Z value in the `Delta` field to 32. When the level is exported and loaded in-game, this platform will now pause for 2 seconds, take 4 seconds to move 32 units, then reverse back to the starting position.

<p align="center"> <img width="590" height="269" src="https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/64559457/f76bd147-2a72-4614-8581-8a8fc37df36e"> </p>

Next, add an ElevatorMover component to the platform named `Mover_Touch`. Let's enable `Wait for Touched` and `Move First`, then tell it to move 16 units on the Y axis. When we export the level, this platform will behave like the first one, but will only start moving once the marble touches it. Feel free to edit the `Move Time` field to make this elevator faster.

<p align="center"> <img width="590" height="269" src="https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/64559457/97a444cd-14bd-40d4-b30b-acdcd5c109fb"> </p>

Next, add an ElevatorMover component to the platform named `Mover_Gem`. We only want this mover to activate if the player has one or more gems. Enable `Move First` and tell it to move 12 units on the Y axis, but set the `Pause Time` to some obscenely high number.

Now, add a GemTrigger component to the platform. Set comparison mode to `Greater Than or Equal` and threshold to 1. Now, when the level is exported, this platform will only move once the gem is picked up!

<p align="center"> <img width="590" height="269" src="https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/64559457/601ffc37-21c5-485c-9501-1e5e9794a3bd"> </p>

Finally, add an ElevatorMover component to the platform named `Mover_Spline`. We want this one to follow the spline `Spline01`, so set its Mode to `Spline`. Drag and drop the Spline01 object from the hierarchy into the `Spline Go` field of the ElevatorMover. To adjust speed on a spline mover, use the `Spline Speed` field instead of the `Move Time` field. Enable `Wait for Touched`, then export the level - when touched, this mover will follow the designated spline!

<p align="center"> <img width="590" height="269" src="https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/64559457/eb256c76-3d12-495f-96f9-3b743cec03a3"> </p>

## Sandbox
<p align="center"> <img width="1087" height="606" src="https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/64559457/b32eede0-76d0-4e4e-bccb-c1f733be3210"> </p>

This scene features a half completed level - it's up to you to use ProBuilder to finish it up.

Here are some techniques you can use to finish the stage:

### Duplication
Select some geometry, then press Control + D to duplicate it. Duplicate the platform underneath the start pad and move the new platform underneath the bumper in front of it.

<p align="center"> <img width="427" height="240" src="https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/64559457/662ec601-2033-49a4-bce3-4170fea93cac"> </p>

You can also duplicate other objects, such as powerups - this can save you time when placing them in your level.

### Material Application
We can apply materials to surfaces by entering Face Selection mode in ProBuilder. Level materials can be found in `Assets/Marble It Up Ultra/Level Materials`.

Navigate to `Level Materials/Physics` to find the material `surface.bounce`. Select the pink tiles of this 2x4 platform, then drag and drop `surface.bounce` onto the platform. This platform will now be bouncy!

<p align="center"> <img width="427" height="240" src="https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/64559457/01e904ec-1077-4e9c-a514-1bc710f2245f"> </p>

Other materials in the Physics folder will change surfaces to gravity surface, ice surface, and lava surface. Try them out!

### ProBuilder Basics
We can create new ProBuilder geometry by clicking `New Shape` in the ProBuilder window. Doing this will create an untextured cube. Move it between the two ends of this bridge framework.

<p align="center"> <img width="401" height="238" src="https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/64559457/0bec9d36-3357-437c-a8c2-6462a0640820"> </p>

We can use Vert, Edge, and Face Selection to manipulate this geometry. Drag the top face down to make it 1 unit tall, then adjust one of the side faces so that it bridges the gap between the two platforms.

<p align="center"> <img width="427" height="240" src="https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/64559457/ae578cca-f335-47ff-830a-33e93b7b3a1a"> </p>

We can extrude the sides of the ramp to create trim by selecting those faces and clicking `Extrude Faces` in the ProBuilder window. To make sure this is set up correctly, click the [+] next to it and make sure `Extrude By` is set to `Face Normal`.

You can also extrude geometry by holding Shift and dragging a face along an axis. This will allow you to quickly build out complex platforms.

<p align="center"> <img width="427" height="240" src="https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/64559457/5e0d6949-875f-4706-a2ce-a1023a579092"> </p>

Finally, we can apply materials to the ramp the same way we applied the bounce material earlier. The texturing will look somewhat off - make sure to check out the [UV Mapping Guide](https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/wiki/UV-Mapping-Tutorial) for information on how to make it look better.

<p align="center"> <img width="400" height="239" src="https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/64559457/b9322c4a-a043-472f-b120-18cc8c9b8a82"> </p>

## Best Practices

All level objects, except for the Main Camera, are split across four "folders" in the scene hierarchy. Each of these folders is marked by an empty GameObject, placed at position `0, 0, 0`. To place a level object in the relevant "folder," simply drag and drop it ontop of the "folder" in the scene hierarchy.

| "Folder" | Purpose |
| :--- | :--- |
| Static | Level geometry and lighting that will _not_ move during gameplay. For each object in here, the `Static` field must checked in the inspector or lighting will not render correctly. |
| Dynamic | Level geometry that _will_ move during gameplay, such as elevators and bashers. |
| Gameplay | Powerups and core level elements, such as gems and the end pad. |
| Skybox | Decorations, such as clouds, stars, signs, and particle effects. |


When your level is ready for export, make sure the Main Camera is in a good spot! This is the view of your level that will be displayed on the level select, and (by default) in the Steam Workshop.

For an easy way to adjust this, simply move around in the viewport to get a good view of your level, then select the Main Camera and press Control + Shift + F to move the Main Camera to the viewport position!

Use these techniques, add platforms, and add powerups to enable the marble to finish the stage. If you need help, unhide the object "ManualExample" for an example of what a completed level might look like!
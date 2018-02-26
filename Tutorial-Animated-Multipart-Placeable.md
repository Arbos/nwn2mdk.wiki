# What is a multipart placeable?

In NWN2, a placeable can be made of several parts. One part must be the **main part** and the other parts are the **attached parts**. Each part is stored in his own MDB file. The attached parts must be named same as the main part followed by an underscore and a two digit number that starts with **01** for the first attached part. For example, the placeable **Chest (01 Medium)** is composed of the following parts:

- **Main part**: PLC_ML_CHESTM01.MDB
- **Attached part**: PLC_ML_CHESTM01_01.MDB

These files, particulary, are stored in **Data\NWN2_Models.zip**, located at the NWN2 installation directory.

# Why we need multipart placeables?

We need multipart placeables in order to apply a different animation curve to each part. For example, the main part of a chest and the attached part have different animations when opening or closing. The main part is always idle while the attached part isn't.

# Placeable Animations

A placeable can have many animations. Each animation is stored in a file named same as the placeable followed by an underscore, the name of the animation and the extension ".GR2". There is a set of standard placeable animations that are used by NWN2:

- *placeable_name*_**IDLE**.GR2: Default animation. Used also for the closed state.
- *placeable_name*_**PLC_OPENIDLE**.GR2: Used for the open state.
- *placeable_name*_**PLC_OPEN**.GR2: Used for the opening animation.
- *placeable_name*_**PLC_CLOSE**.GR2: Used for the closing animation.
- *placeable_name*_**PLC_TURNON**.GR2: Used for the activating animation.
- *placeable_name*_**DR_OPEN1**.GR2: Used for the opening door animation (direction 1, e.g. push).
- *placeable_name*_**DR_OPEN2**.GR2: Used for the opening door animation (direction 2, e.g. pull).

For an animated placeable, only the **_IDLE** animation is required.

For the placeable **Chest (01 Medium)**, we find in **Data\lod-merge.zip** two animations:

- PLC_ML_CHESTM01_IDLE.GR2
- PLC_ML_CHESTM01_PLC_OPENIDLE.GR2

# Animation Blending

As you could see before, the placeable **Chest (01 Medium)** only has two animations:

- **PLC_ML_CHESTM01_IDLE.GR2**: Idle animation for the closed state.
- **PLC_ML_CHESTM01_PLC_OPENIDLE.GR2**: Idle animation for the open state.

However, if you click the chest in game to open or close it, you will see opening and closing animations. Why is that? That is because the transition from one animation to another animation is not instant. Instead, the NWN2 engine transitions gradually, blending the two animations. This way, if you want to animate a placeable, you can save from making some animations as long as the blending produces the result you want.

Note: For the animation blending to work, the **_IDLE** animation must have only one frame.

# Converting animated multipart placeable from NWN2 to FBX

To convert an animated multipart placeable to FBX you must pass to **nw2fbx** all the parts of the placeable and an animation. We are going to take as example the placeable **Weather Vane**. Drag & drop these files to **nw2fbx**:

- PLC_MC_WVANE01.mdb
- PLC_MC_WVANE01_01.MDB
- PLC_MC_Wvane01_idle.GR2

We are going to analyze the generated FBX. This is a screenshot of Blender with the FBX imported into it.

[[img/weather_vane.jpg]]

- The main part, **PLC_MC_WVANE01**, is child of the empty object **PLC_MC_WVANE01.PIVOT**. This is as explained in the animated placeable tutorial.
- The attached part **PLC_MC_WVANE01_01** is child of the main part.
- If you play the animation, you will see that each part has a different animation. The main part, which is the base part, remains still while the attached part rotates erratically as a consequence of the wind.

# Converting animated multipart placeable from FBX to NWN2

**TO BE DONE**
# Converting FBX to MDB/GR2

Open Windows Explorer and select one FBX. Drag and drop on **fbx2nw-dragdrop.cmd** (this file is located at the MDK directory). The outputs are:

* log.txt located at the MDK directory
* One MDB located at the **output** directory of the MDK. The MDB could be empty. The name of the MDB is the name of the FBX but with extension '.MDB'.
* For each FBX skeleton, one GR2 skeleton  located at the **output** directory of the MDK (_not implemented yet_).
* If the FBX has an animation, one GR2 animation located at the **output** directory of the MDK. The name of the GR2 is the name of the FBX but with extension '.anim.gr2'.

# Exporting a FBX from Blender

In order for a FBX to be correctly processed by **fbx2nw**, you need the following:

* If there are meshes, make sure that **Tangent Space** is checked in the **Geometries** tab.
* If there are skeletons, uncheck **Add Leaf Bones** and set **Primary Bone Axis** to **Z Axis** in the **Armatures** tab.
* If there are animations, make sure that **Baked Animation** is the only checked option in the **Animation** tab.


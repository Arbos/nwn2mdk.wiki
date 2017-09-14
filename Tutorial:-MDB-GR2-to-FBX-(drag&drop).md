# Converting MDB/GR2 to FBX

Open Windows Explorer and select one or more MDB files and/or one or more GR2 files. Drag the selected files and drop on **nw2fbx-dragdrop.cmd** (this file is located at the MDK directory). The outputs are:

* log.txt located at the MDK directory
* One FBX located at the **output** directory of the MDK containing the conversion of the input files. The name of the FBX is the name of file that was clicked when starting the drag operation but with 'fbx' extension.

# Importing the FBX into Blender

If you are importing a FBX containing skeletons you need to check **Automatic Bone Orientation** in the **Armature** tab.
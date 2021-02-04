# How does the Virtual Set Window Plugin Work? 

### 1. Descritpion of Components

The PlugIn has 3 major components: 

![White_Box_ABC.png](https://github.com/RhinoxHide/VirtualSetWindow/blob/main/Screenshots_Full_HD/White_Box_ABC.png)

**A: The Tracker:**
The tracker is linked to the tracking device in the real world. This could be anything from a phone to a vive tracker for example. In Unreal it is represented by the little smartphone model. 

**B: The Screen:** 
The screen represents your display in the real world. This Object has to be the main camera in your scene.  Its position is static. 

**C: The Image**
The image is a canvas that also has a capturing function (represented by the camera model mesh).

**The Image Object captures the world behind the Image plane and maps it into a material, taking into account the position of the Tracker.**

### 2. Blueprint Overview

**a) Mat_Image_UVs**

![MF_Image_UVs.png](https://github.com/RhinoxHide/VirtualSetWindow/blob/main/Screenshots_Full_HD/MF_Image_UVs.png)
The MF_Image_UVs Blueprint takes the Camera Relative World position, the Camera Position and based on that puts out Screen UVs. 

*UV? -> UVs are used to map 3D Polygons to 2D Pictues*

**b) Mat_Image**

![Mat_Image](https://github.com/RhinoxHide/VirtualSetWindow/blob/main/Screenshots_Full_HD/Mat_Image.png)

The Mat_Image takes the UV Parameters that Mat_Image_UVs puts out and creates a applicable texture based on them.

**c) Render Target**

![RT_Image](https://github.com/RhinoxHide/VirtualSetWindow/blob/main/Screenshots_Full_HD/RT_Image.png)

The Render Target is the part of "The Image (C)" that displays what the is captured in the scene behind the Image component. The Render Target gets its information from the VSW_Image Blueprint: 

**d) VSW_Image**

![VSW_Image](https://github.com/RhinoxHide/VirtualSetWindow/blob/main/Screenshots_Full_HD/VSW_Image.png)
The VSW_Image Blueprint is attached to the Render Target. I creates a dynamic material instance from the material that the Mat_Image creates. 
Also the field of view parameter that is accessable in the plugin settings gets fetched inside this blueprint and gets connected to the FOV Angle. 

**e) VSW_Screen

The Screen Blueprint is attached to the Screen Component (B) and represents the **intersection between the real world and the virtual world**. 

![VSW_Screen](https://github.com/RhinoxHide/VirtualSetWindow/blob/main/Screenshots_Full_HD/VSW_Screen.png)

The blueprint fetches the screen width and screen height to set it in relation with the camera component. 
The screen size can be adjusted through the plugin seetings. 

**f) VSW_Tracker

Lastly the tracker blueprint is attached to the Tracker component (A) and updates its position each event tick, which means each frame. 

![VSW_Tracker](https://github.com/RhinoxHide/VirtualSetWindow/blob/main/Screenshots_Full_HD/VSW_Tracker.png)


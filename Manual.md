# How to install and use virtual set window plugin.



1. Move the plugin folder "virtualsetwindow" into your unreal plugin folder. On Windows it is usually located under C:\Program Files\Epic Games\UE_x.xx\Engine\Plugins\VirtualProduction.

2. Open or create your unreal project.

3. Go to Edit -> Plugins, activate Virtual Set Window and restart unreal engine.

![vsw-install_plugins](https://github.com/RhinoxHide/VirtualSetWindow/blob/main/Screenshots_Manual/vsw-install_plugins.png)

4. Open "virtualsetwindow Content" in the content browser of your project.
Move VSW_Image, VSW_Screen and VSW_Tracker into your scene.
Attach VSW_Image and VSW_Tracker to your tracker object.
VSW_Screen has to have the same coordinates as your tracker.
Give VSW_Tracker the coordinates 0, 0, 0 and VSW_Image the x coordinate of 700 relative to your tracker.
![vsw-attach-distance](https://github.com/RhinoxHide/VirtualSetWindow/blob/main/Screenshots_Manual/vsw-attach-distance.jpg)

5. Open the level blueprint and set it up as shown. You can find the reference to VSW_Screen easily if you've selected it before opening the level blueprint. To find "Set View Target with Blend" you have to uncheck "Context Sensitive"
![vsw-attach-distance](https://github.com/RhinoxHide/VirtualSetWindow/blob/main/Screenshots_Manual/vsw-attach-distance.jpg)

6. To change the aspect ratio or field of view open VSW_Settings. 
![vsw-settings](https://github.com/RhinoxHide/VirtualSetWindow/blob/main/Screenshots_Manual/vsw-settings.PNG)
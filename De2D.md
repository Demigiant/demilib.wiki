#De2D

> [[Download|Downloads]]  

![](https://raw.githubusercontent.com/Demigiant/demilib/develop/screenshots/animated/De2D_sceneContextMenu_align.gif)  
![](https://raw.githubusercontent.com/Demigiant/demilib/develop/screenshots/animated/De2D_autoSorter.gif)  

#Scene Panel Features
*Extra Scene Panel context menu (can be disabled in Unity's Preferences).*  
Adds a context menu in the Scene Panel, which will activate in case one or more SpriteRenderes are selected and the user right-clicks in the Scene. Comes with the following features:
+ **Align to [camera]:** shows all orthographic cameras, with submenus that allow to align the selected sprites to the camera bounds.

#Components

###De2DAutoSorter
Automatically sets the sortOrder of sprites based on their level in the Hierarchy (similar to how UGUI does with its elements).

###De2DCamera
Allows to automatically adapt an orthographic camera's aspect to the given pixel width/height.

###DeRendererSortOrder
Allows to set the sortOrder of Renderers, not just SpriteRenderers.
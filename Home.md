# DemiLib
Various utility libraries for Unity (alpha). V2 of my previous libs, [HOUnityLibs](https://code.google.com/archive/p/hounitylibs/).  
Developed by Daniele Giardini - http://www.demigiant.com

**You can get it all, or only single configurations, from the [[downloads section|Downloads]].**

## Core libraries (min Unity 5.6.7)
#### DemiEditor
A library with various UnityEditor utils, plus GUI methods to draw nicer Editor Inspectors/Panels.   
**IMPORTANT:** Before using any DeGUI method be sure to initialize DeGUI inside your OnGUI/OnInspectorGUI by calling `DeGUI.BeginGUI()`.
#### DemiLib
Integrates with DemiEditor to allow customization of colors. Uses custom Skin and Color structs that return the correct value depending on Unity's skin (normal or dark)

## Extra libraries (see minimum Unity version on each library)
Extra Libraries are independent from each other, but may require the Core libraries (DemiLib and DemiEditor).
### De2D (min Unity 5.6.7) - [[Wiki Page|De2D]]
*Requires Core libraries*  
Miscellaneous components useful for 2D (like De2DCamera and De2DAutosorter).
### DeAudio/DeAudioEditor (min Unity 5.6.7) - [[Wiki Page|DeAudio]]
![](https://raw.githubusercontent.com/Demigiant/demilib/develop/screenshots/DeAudioManager_inspector.png)  
*Requires Core libraries and DOTween*  
Audio manager.
### Debugging (min Unity 5.6.7)
*Requires Core libraries*  
A barebone debug library, which I plan to expand later.
### DeEditorTools (min Unity 2018.4.0) - [[Wiki Page|DeEditorTools]]
*Requires Core libraries*  
Miscellaneous editor panels, an extra SceneView context menu, and options to color and apply icons to objects in the Hierarchy and folders in the Project.   

![](https://raw.githubusercontent.com/Demigiant/demilib/develop/screenshots/animated/DeEditorTools_deHierarchy_colors.gif)   
![](https://raw.githubusercontent.com/Demigiant/demilib/develop/screenshots/animated/DeEditorTools_deProject_02.gif)   
![](https://raw.githubusercontent.com/Demigiant/demilib/develop/screenshots/DeEditorTools_scenespanel.png)   
![](https://raw.githubusercontent.com/Demigiant/demilib/develop/screenshots/DeEditorTools_buildpanel.png)   
### DeExtensions (min Unity 5.6.7)
Miscellaneous runtime extensions. Very barebone for now.
### DeInspektor (Unity 5.4 or later) - [[Wiki Page|DeInspektor]]
*Requires Core libraries*  
A series of class/property/decorator attributes to make nicer Inspectors or to set class options.
### DeUtils (min Unity 5.6.7)
Miscellaneous runtime utilities. Very barebone for now.
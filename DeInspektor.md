# DeInspektor

> [[Download|Downloads]]  

![](https://raw.githubusercontent.com/Demigiant/demilib/develop/screenshots/DeAttributes_examples.png)  

### Automatic Features
*Extra Inspector features (can be disabled in Unity's Preferences).*  
Features automatically implemented in all default Inspectors when DeInspektor is in your project.
+ **Advanced lists:** lists/arrays with header buttons (add element / clear list) and single element extra buttons (drag/delete/insert).
+ **Change Component Order:** two buttons added on every non-custom component inspector header, that allow to move a component up or down in the gameObject sort order.

### Attributes
*Added to class declarations/fields/methods.*  
A series of **class/property/decorator attributes** to make nicer Inspectors or to set class options. All attributes are placed directly inside a MonoBehaviour, and don't require custom Inspectors/Editors. 

# Usage
### Automatic Features
Just place DeInspektor in your project and all auto-features will work (like custom lists).  
**NOTE:** you can disable auto-features (and use only attributes) in Unity's *Preferences > DeInspektor*.
### Attributes
Import the `DG.DeInspektor.Attributes` namespace and you're good to go. All attributes have XML comments to help you understand their usage.  
[Here's an example class](https://github.com/Demigiant/demilib/blob/develop/DemiLib.UnityTests.Unity5/Assets/_Examples/DeAttributes/DeAttributesExample.cs) that shows their usage (*it's the class that draws the Inspector in the image above—that is, if I updated the image recently*).  
**NOTE: still BETA, the APIs might change.**

# Class Attributes
*Used over class declarations. Only one attribute of the same type per class.*  
**[DeComponentDescription]** Shows the given description in a text above any other Component element, including the Script reference.  
**[DeScriptExecutionOrder]** Allows to set the script execution order of a MonoBehaviour directly via code.

# Decorator Attributes
*Used over serialized fields. Multiple attributes of the same type are allowed.*  
**[DeComment]** Writes a comment with options for color, background color, margins and font size. Supports rich-text.  
**[DeDivider]** Draws a divider with options for size, color and margins.  
**[DeHeader]** Draws a header label with options for color, background color, size, alignment, margins and draw mode.  
**[DeImage]** Draws a texture with options for max width/height.  
### Special Decorator Attributes
**[DeButton]** Draws a button that calls the given method of the given class with the given parameters, with options for color shades and position. You can place as many DeButton as you want under each other, as long as after the last attribute (DeButton or not) there's a field.  
**[DeDisabled]** If the given condition is met, disables its related field. Works like *DeConditional*, but can be combined with other attributes.  
### Group Decorator Attributes
*NOTE: you can nest groups inside other groups (both of the same and of different types).*  
**[DeBeginDisabled]** If the given condition is met, disables all following fields until a *DeEndDisabled* is found.  
└ **[DeEndDisabled]** Ends a conditionally disabled group started with *DeBeginDisabled*. The disabled group will include the field over which this attribute is placed.  
**[DeBeginGroup]** Groups all following fields inside a box-styled skin, until a *DeEndGroup* is found.  
└ **[DeEndGroup]** Ends a group started with *DeBeginGroup*. The group will include the field over which this attribute is placed.  

# Property Attributes
*Used over serialized fields. Only one per field.*  
**[DeColoredLabel]** Colors the label (text and background) of the property.  
**[DeConditional]** Hides or disables a property based on the given conditions.  
**[DeEmptyAlert]** Only for object references or strings: marks them in red if empty or null.  
**[DeImagePreview]** Only for sprites/textures: shows a bigger image preview than Unity's default.  
**[DeLayer]** If assigned to an int value, shows a popup to assign it a Layer index.  
**[DeRange]** Works like Unity's Range attribute, but has extra options for custom label, plus also works with DemiLib's Range structs.  
**[DeSortingLayer]** If assigned to an int value, shows a popup to assign it a SortingLayer index.  
**[DeToggle]** Shows a toggle button instead of the usual checkbox, with options for positioning.  

# Method Attributes
*Used over methods (public, private, static or dynamic). Multiple attributes of the same type are allowed.*  
**[DeMethodButton]** Draws a button that calls the given method with the given parameters. Can be placed multiple times over the same method (in case you want to call it with different parameters).
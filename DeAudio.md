#DeAudio + DeAudioEditor

> [[Download|Downloads]]

![](https://raw.githubusercontent.com/Demigiant/demilib/develop/screenshots/DeAudioManager_inspector.png)  
*Requires Core libraries and DOTween*  
A simple and straighforward Audio manager.

##DeAudioManager
###Mode A
Store it as a prefab and load it at runtime. Used to create and setup all the audio groups (DeAudioGroup) you will use.
###Mode B
If you don't care about having separate audio groups, just call `DeAudioManager.Init()` to initialize it, and then `DeAudioManager.Play(parameter)` to play an audio file.

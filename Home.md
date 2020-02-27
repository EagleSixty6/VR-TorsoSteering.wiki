The project is the basement for a scientific experiment and implements different seated locomotion techniques, including virtual-body-directed, torso-directed, and gaze-directed steering each combined with either a leaning or a joystick based interface. An example run of the performed study is visible here:

https://www.youtube.com/watch?v=96Tb6vjb5-8&t=206s

# How-To
* VR integration is solved by SteamVR and Unity, thus you have to install both.
* To use all locomotion techniques you need a gamepad and a position tracker mounted to the user's chest.
* Before starting, make sure that the TorsoTracker object in the scene hierarchy is connected to the right chest tracker. (Steam VR_Tracked Object > Index > $YourTrackerID$).
* The order of locomotion techniques, levels, and questionnaires is adaptable in the editor interface of the SessionManager.

# Note
Please contact me if you need textures for the temples, because of licenses they are not included.

# External Assets
The project uses and includes at least parts of the following external assets:

* [SteamVR Plugin](https://assetstore.unity.com/packages/tools/integration/steamvr-plugin-32647) by _Valve Corporation_
* [Standard Assets](https://assetstore.unity.com/packages/essentials/asset-packs/standard-assets-for-unity-2017-3-32351) by _Unity Technologies_
* [TextMesh Pro](https://assetstore.unity.com/packages/essentials/beta-projects/textmesh-pro-84126) by _Unity Technologies_
* [Sound FX - Retro Pack](https://assetstore.unity.com/packages/audio/sound-fx/sound-fx-retro-pack-121743) by _Zero Rare (Levi Moore)_
* [Cobblestone Texture - Tileable](https://assetstore.unity.com/packages/2d/textures-materials/roads/cobblestone-texture-tileable-18937#description) by _George Panayiotou_

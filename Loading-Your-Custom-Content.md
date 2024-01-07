
### Loading Your Custom Level (Manually via BepInEx Plugin)

***


To manually register your Custom Dungeon with LethalLevelLoader, You need to do the following;

**Note: The following steps must be executed before `GameNetworkManager.Awake()` in order for relevant dungeon prefabs to be registered for network syncing.**

1. Obtain & Load your AssetBundle containing your relevant DunGen files.

2. Create a new `ExtendedLevel : ScriptableObject` instance for your Custom Level.

3. Add your ExtendedLevel to the `AssetBundleLoader.obtainedExtendedLevelsList` List.



### Loading Your Custom Level (Automatically via AssetBundles)

***


1. Add the `LevelLevelLoader.dll` to your Unity Project.

2. Create a new `ExtendedLevel : ScriptableObject` and fill in the provided values with your relevant content.

3. Build an AssetBundle including all relevant Custom Level assets.

4. Change the file extension to `.lethalbundle`

5. Move the AssetBundle to anywhere inside the `/LethalCompany/BepInEx/plugins/` folder.

### Loading Your Custom Dungeon (Manually via BepInEx Plugin)

***


**Note: The following steps must be executed before `GameNetworkManager.Awake()` in order for relevant dungeon prefabs to be registered for network syncing.**

To manually register your Custom Dungeon with LethalLevelLoader, You need to do the following;

1. Obtain & Load your AssetBundle containing your relevant DunGen files.

2. Use `AssetBundleLoader.RegisterDungeonContent(DungeonFlow dungeonFlow)` with your provided DungeonFlow asset.

3. Create a new `ExtendedDungeonPreferences : ScriptableObject` instance for your Custom Dungeon.

> _(You can also create your own ExtendedDungeonPreferences in your Unity Project for easier tweaking and provide it here instead)_

4. Use `DungeonFlow_Patch.CreateExtendedDungeonFlow(dungeonFlow, defaultRarity, sourceName, extendedDungeonPreferences, firstTimeDungeonAudio)`
with your provided assets.

Example

```cs
AssetBundle myAssetBundle;
DungeonFlow myDungeonFlow = myAssetBundle.LoadAsset<DungeonFlow>("MyDungeonFlow.asset");
AudioClip myFirstTimeDungeonAudio = myAssetBundle.LoadAsset<AudioClip>("MyDungeonAudio.asset");

AssetBundleLoader.RegisterDungeonContent(myDungeonFlow);

ExtendedDungeonPreferences myExtendedDungeonPreferences = ScriptableObject.CreateInstance<ExtendedDungeonPreferences>();

myExtendedDungeonPreferences.levelTagsList.Add(new StringWithRarity("Canyon", 150));
myExtendedDungeonPreferences.levelTagsList.Add(new StringWithRarity("Tundra", 20));

DungeonFlow_Patch.CreateExtendedDungeonFlow(myAssetBundle, 25, "MyModName", myExtendedDungeonPreferences, myFirstTimeDungeonAudio);
```
### Loading Your Custom Dungeon (Automatically via AssetBundles)

***


As of 1.0.0 this feature is not currently implemented.
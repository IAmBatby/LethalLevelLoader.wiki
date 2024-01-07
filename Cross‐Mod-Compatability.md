***

### Overriding SelectableLevel Dungeon Size Multiplier

`int sizeMultiplierMin;`

`int sizeMultiplierMax;`

`float sizeMultiplierClampPercentage`

If the currentLevel `factorySizeMultiplier` is below the `sizeMultiplierMin` or above the `sizeMultiplierMaz` values, the following line will be applied

```
SizeMutiplier = Mathf.Lerp(sizeMultiplierMax, currentLevel.factorySizeMultiplier, sizeMultiplierClampPercentage);

//Examples

Mathf.Lerp(3, 4, 0f);
//Dungeon Size Is Clamped To 3 (SizeMultiplierMax).

Mathf.Lerp(3, 4, 1f);
//Dungeon Size Is Clamped To 4 (Unaltered).

Mathf.Lerp(3, 4, 0.5f);
//Dungeon Size Is Clamped To 3.5 (In-Between Of SizeMultiplierMax And The Provided Dungeon Size)

```

***

### Dynamically Injecting DungeonFlow's Into SelectableLevel via Route Price

`List<(Vector2,Int)> dynamicRoutePricesList`

* A check to see if the currentLevel `ExtendedLevel.routePrice` is between the `Vector2.x` and `Vector2.y`

***

### Dynamically Injecting DungeonFlow's Into SelectableLevel via Level Tags

`List<(String,Int)> levelTagsList`

* A string comparison between the names provided in the list and the currentLevel's `ExtendedLevel.levelTags`

* _Vanilla Level's have been assigned relevant tags, See at the bottom of this page._

***

### Dynamically Injecting DungeonFlow's Into SelectableLevel via Level SourceName

* A string comparison between the names provided in the list and the currentLevel's `ExtendedLevel.sourceName`
* _Vanilla Level's will have this as "Lethal Company"_

`List<(String,Int)> manualLevelSourceReferenceList`

***

### Dynamically Injecting DungeonFlow's Into SelectableLevel via Level PlanetName

`List<(String,Int)> manualLevelNameReferenceList`

* A string.Contains check between the names provided in the list and the currentLevel's `PlanetName`

***

## Deprecated


_bool enableInjectionViaLevelCost_

_public int levelCostMin_

_int levelCostMax_


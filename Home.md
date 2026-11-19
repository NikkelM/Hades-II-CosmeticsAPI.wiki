# CosmeticsAPI wiki

This wiki will list all known new cosmetics groups created for vanilla obstacles by mods - if you want to create a variant for one of these, please use the listed `Id` to create the group.
If a group does not yet exist, please use the naming scheme as described in the [Readme](https://github.com/NikkelM/Hades-II-CosmeticsAPI#creating-a-new-cosmetics-group), and create an issue on this repository so I can add it to the list here and in the Thunderstore wiki.
Include the `Id` and `CosmeticAnimationPath` you used, as well as the dimensions of the (vanilla) texture.

You should also **always** have code in your mod to ensure the default cosmetic doesn't already exist before you register it - even if you're currently the only mod using this vanilla obstacle, as another mod may choose to also use it in the future.
E.g. if the `Id` listed in the table below is `ModCosmetic_CrossroadsCardAltar03Float`, then you should create your new cosmetic like this (other properties omitted):

```lua
if not game.WorldUpgradeData["ModCosmetic_CrossroadsCardAltar03Float"] then
	CosmeticsAPI.RegisterCosmetic({
		Id = "ModCosmetic_CrossroadsCardAltar03Float",
		CreateCosmeticsGroup = true,
        -- Other required and optional properties
	})
end
```

## Known new cosmetics groups

If you find that another mod has already created the default, get in contact with the author through their GitHub page or on our [community Discord](https://discordapp.com/invite/KuMbyrN) and they should be able to share any additional assets or information you need.

| Id | CosmeticAnimationPath/TextureAnimation | Texture dimensions | Description | Added by mod(s) |
| -- | -------------------------------------- | ------------------ | ----------- | --------------- |
| `ModCosmetic_CrossroadsCardAltar03Float` | `Tilesets\\Crossroads\\Crossroads_CardAltar_03` | 433x468 | The floating "board" above the Altar of Ashes | [Zagreus' Journey](https://github.com/NikkelM/Hades-II-HadesBiomes/blob/18bc143907c15569bc04f8528e30f7c2215f1385/src/Scripts/CosmeticsData.lua#L6048) |
| `ModCosmetic_Crossroads_CardAltar_Terrain_On01` | `Tilesets\\Crossroads\\Crossroads_CardAltar_Terrain_On01` | 317x262 | The floor light when approaching the Altar of Ashes | [MelinoeCallsForAid](https://github.com/Tal-lev/MelinoeCallsForAid/blob/964c38caaaa4245038554f4f03ff0645614bb81d/src/Cosmetics.lua#L307) |

Note: If you need to extract base game textures, use [deppth2](https://pypi.org/project/deppth2/).
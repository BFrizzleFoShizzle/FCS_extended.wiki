FCS_extended Plugin DLLs are loaded from mod directories. A JSON config file named `FCS_extended.json` must be placed in the root of the mod that the plugin is in. This JSON file should contain an array of strings named `FCS_Plugins` containing the path of all FCS_extended plugins that the mod contains. E.g. for the WorldStates plugin:

(contents of `Kenshi/mods/WorldStates/FCS_extended.json` with plugin at `Kenshi/mods/WorldStates/WorldStates_FCS.dll`)
```
{
	"FCS_Plugins" : ["WorldStates_FCS.dll"]
}
```

There is currently no system for disabling plugins, if you want to disable a plugin, rename or modify the `FCS_extended.json` file for the mod that contains the plugin.

Example plugins can be found in the [KenshiLib_Examples repo](https://github.com/BFrizzleFoShizzle/KenshiLib_Examples/tree/master) in projects named `*_FCS`.
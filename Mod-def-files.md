FCS_extended will automatically load any def file named `fcs.def` from the root of any mods in `[Kenshi install]/mods/`. Mod def files are loaded after the vanilla Kenshi def files.

Layout and enum definitions in def files are merged so plugins only need to define the values that are relevant to them.

### Enums

Most enum definitions can be modified, including some that aren't modifiable in the regular FCS (e.g. `DialogConditionEnum`). If an enum isn't defined in the vanlla def files, you can initialize the enum with the hard-coded values defined in the FCS by putting an empty enum definition in your def file. E.g.:

```
enum DialogConditionEnum { }
```

The best-practice way of adding custom enum values to enums that are not defined in the vanilla def files is to put the empty enum definition before your own definition, e.g.:

```
enum DialogConditionEnum { }
enum DialogConditionEnum { DC_MY_CUSTOM_VALUE_1=1100, DC_MY_CUSTOM_VALUE_2 }
```
In order to reduce conflicts between plugins, it is advisable to pick a unique enum integer value for the base of your mods enums. A good way of doing this is to __**generate a random number**__ between 11 and 654 and multiply by 100 (giving a value between 1100 and 65400).

If you wish to modify an existing def file, you can do so using [def file patches](def-file-patches).
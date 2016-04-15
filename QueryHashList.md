# QueryHashList

**NOTE**: To have the full power of this tool, you'll have to rename `00_generated.namelist`, launch [[GenerateNameList]] and wait a bit. Then, remove the new `00_generated.namelist` and give the renamed `00_generated.namelist` its original name. This process is mandatory if you want `QueryHashList` to handle cross references (see what other files reference the same object-id, event, identifier, ...) and a more complete hash DB. This isn't included in the repository 'cause that's a total of ~300Mo. It should only take something like 20minutes on a HDD, less on a SSD.

## purpose

Is there a hash (object-id, event, integer, ...) that you want to know the name, files that also reference it, or the category of hash it is ?

Is there a string that you would like to know if it is in the current `namelist` (list of known strings for identifier hash), if any RTPC file reference it and if any what files does reference it ?

`QueryHashList` gives you instantaneous answers in exchange of 2Go of memory.


## how to use it

You'll notice the `HASH> ` prompt. Enter your hash in either its hexadecimal form (`FFFFEC2C`), its decimal form (`+4294962220`, also handle negative numbers. The `+` or `-` prefix are important) or its string form (`#weapon_type` again, the `#` prefix is important).

Press enter.

## how to quit it

`Ctrl-C`

## result interpretation

```
HASH> #w141_rpg_uvk_13
  hash found in identifier
  found string: w141_rpg_uvk_13
  used in archives_win64/game2.arc:settings/spawn_weapon_defs.bin
```

- `hash found in identifier`: it tells that the hash has been found in the file `identifier.hashlist`. It also tells that the hash is used as a RTPC identifier (the name or id of a `<value>...</value>` tag).
- `found string: w141_rpg_uvk_13`: this means that one of the `.namelist` file has an entry that matches the hash. Here, as we entered a string, this mean that the string is in the `namelist`. If the string is referenced in `identifier` and there's no `found string`, you've just found a new string ! (write it in `01_custom.namelist`).
- `used in archives_win64/game2.arc:settings/spawn_weapon_defs.bin`: this file reference it (in that case, use it as an identifier). The file is located in `archives_win64/game2.arc`, in the directory `settings` and has the name `spawn_weapon_defs.bin`.

----

```
HASH> FEE1DEAD
  hash not found
```
No luck: your hash hasn't been found in any RTPC file.

----

```
HASH> D55AFFFF
  reverse hash found in event-values
  reverse hash found in object-id-value
  reverse used in archives_win64/game32.arc:editor/entities/[...]/shock_trooper.ee:editor/[...]/shock_trooper.epe
  reverse used in archives_win64/game35.arc:editor/entities/[...]/v0505_[...]random.ee:editor/[...]/v0505_[...]random.epe
  reverse used in patch_win64/game1.arc:editor/entities/[...]/v0505_car_solar_oldtruck_commercial_cargo_random.epe
```
The hash `D55AFFFF` hasn't been found anywhere, but its "other" endian (swapped/reversed) form has been found (here it's `FFFF5AD5`).
hash with either `FFFF` or `0000` have a very high probability to be referenced as either `even-values` or `object-id-values`.


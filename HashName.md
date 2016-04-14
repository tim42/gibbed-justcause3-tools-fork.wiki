# HashName

This is the most basic executable (with [[SkyFortressPacker]]). Its sole purpose is to hash a string and print its hash in the hexadecimal form.

## Hashing a path / file

JC3 store hash instead of names for files, that's why when the name of a file is unknown the Unpack executable will create a file with a name that look like `0F44DE01.adf`.

How to get the hash of a file ?
JC3 doesn't uses backslashes as separator but slashes instead. So for a file, say `editor\entities\jc_weapons\w201_minigun\w201_minigun.wtunec`, you will have to enter `editor/entities/jc_weapons/w201_minigun/w201_minigun.wtunec`, with no trailing slash.

## .stringlookup files

`.stringlookup` files hold the translation into multiple languages of the subtitles, the text, ... of JC3. It basically have this architecture:
```
language-en:
    key1: string1
    key2: string2
    key3: string3
language-fr:
    key1: chaîne1
    key2: chaîne2
    key3: chaîne3
language-de:
    key1: saite1
...
```
Where `key1` is not a string but the hash of a string, hash that you can obtain with `HashName`.

In other file (like `profile/item.onlinec`) you will find the reference to the entry with a property that has most probably the `string-hash` (or maybe `uint`/`int`) type. If the type is `string-hash`, the value should be the string you used to obtain the hash in the `.stringlookup` file. If the type is either `uint` or `int`, the value is the hash itself.